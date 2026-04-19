---
name: set-backend
description: Route a specific NanoClaw group to a different model backend (e.g. local inference via LM Studio / Ollama) instead of the host's default Anthropic credentials. Use when the user wants a group to run on a local model, a different provider, or to override the base URL, auth token, or model per-group.
---

# Set per-group backend

Each NanoClaw group can override its model backend independently via `containerConfig.backend`. Groups without a backend keep using the host's default Anthropic credentials (injected by OneCLI). This skill configures a single group.

## What you can override

| Field | Purpose | Typical value for local inference |
|---|---|---|
| `baseUrl` | `ANTHROPIC_BASE_URL` the container points at | `http://localhost:1234` (LM Studio) |
| `authToken` | `ANTHROPIC_AUTH_TOKEN` | `lmstudio` |
| `apiKey` | `ANTHROPIC_API_KEY`. Pass `""` to clear. | `""` |
| `model` | Explicit model id | `qwen/qwen3.6-35b-a3b` |
| `attributionHeader` | When `false`, sets `CLAUDE_CODE_ATTRIBUTION_HEADER=0` | `false` for local |

Host-side, `localhost` and `127.0.0.1` in `baseUrl` are rewritten to `host.docker.internal` automatically so the container can reach the host. If that doesn't resolve (e.g. Apple Container on macOS 26 without Docker Desktop), set `baseUrl` to the bridge IP directly (typically `http://192.168.64.1:1234`).

## Workflow

### 1. Ask the user what they want

Ask:

- Which group? (run `sqlite3 store/messages.db "SELECT jid, name, folder FROM registered_groups;"` to list them)
- Which backend? Common presets:
  - `clud` — mirror the user's `~/.zshrc` alias: `baseUrl=http://localhost:1234`, `authToken=lmstudio`, `apiKey=""`, `model=qwen/qwen3.6-35b-a3b`, `attributionHeader=false`
  - `ollama` — `baseUrl=http://localhost:11434`, user-provided model
  - `custom` — ask for each field
  - `reset` — remove the backend override (group falls back to host defaults)

### 2. Update the `container_config` JSON for that row

Load the current `container_config` (may be null), merge in the new `backend` subtree, write it back. Do **not** overwrite other fields like `additionalMounts` or `timeout`.

Use Node from the repo root so the SQLite database path and driver match what NanoClaw uses:

```bash
node --input-type=module -e "
import Database from 'better-sqlite3';
import path from 'path';

const jid = process.env.GROUP_JID;
const backendJson = process.env.BACKEND_JSON; // or empty string to clear
const db = new Database(path.resolve('store/messages.db'));
const row = db.prepare('SELECT container_config FROM registered_groups WHERE jid = ?').get(jid);
if (!row) { console.error('Group not found: ' + jid); process.exit(1); }
const cfg = row.container_config ? JSON.parse(row.container_config) : {};
if (backendJson === '') { delete cfg.backend; } else { cfg.backend = JSON.parse(backendJson); }
const next = Object.keys(cfg).length ? JSON.stringify(cfg) : null;
db.prepare('UPDATE registered_groups SET container_config = ? WHERE jid = ?').run(next, jid);
console.log('Updated', jid, '→', next);
"
```

Pass the group's JID via `GROUP_JID` and the serialized backend object via `BACKEND_JSON`. For the `clud` preset:

```bash
GROUP_JID="<group-jid>" BACKEND_JSON='{"baseUrl":"http://localhost:1234","authToken":"lmstudio","apiKey":"","model":"qwen/qwen3.6-35b-a3b","attributionHeader":false}' node --input-type=module -e "..."
```

To reset: set `BACKEND_JSON=""`.

### 3. Restart NanoClaw so the new config is loaded on next container spawn

The host process caches registered groups in memory. Restart it:

```bash
# macOS (launchd)
launchctl kickstart -k gui/$(id -u)/com.nanoclaw

# Linux (systemd)
systemctl --user restart nanoclaw
```

If the user is running `npm run dev` in a terminal, tell them to restart that process.

### 4. Prerequisites for local inference

Before the group can actually talk to a local model:

1. A local OpenAI/Anthropic-compatible server is running on the host:
   - LM Studio: launch the app, load the target model (e.g. `qwen/qwen3.6-35b-a3b`), start the server on port 1234. Enable Anthropic-compatible mode if the version supports it.
   - Ollama with a proxy: run Ollama, front it with a proxy that exposes the Anthropic API shape (e.g. `claude-code-router`, `litellm`).
2. The container runtime can reach the host. Docker Desktop does this natively. Apple Container on macOS 26 requires the pfctl + IP forwarding setup documented in `docs/APPLE-CONTAINER-NETWORKING.md`.

### 5. Verify

Send a test message to the configured group and confirm:

- Container spawns (check `logs/{groupFolder}/container-*.log` for the args — you should see `-e ANTHROPIC_BASE_URL=http://host.docker.internal:1234` etc.)
- LM Studio / Ollama shows a request arriving
- A response comes back through the channel

If the container starts but the model never responds, re-check `baseUrl` reachability from inside the container:

```bash
docker run --rm --add-host=host.docker.internal:host-gateway nanoclaw-agent:latest \
  curl -s --connect-timeout 3 http://host.docker.internal:1234/v1/models
```

## Notes

- `backend.harness` is reserved for a future Pi-based runtime. Leave it unset today; only `claude-code` is consumed.
- OneCLI will still attempt to configure HTTPS interception for the container. That's harmless for local-only groups — local traffic bypasses the gateway. If you see "OneCLI gateway not reachable" in the logs for a local-only group, you can ignore it.
- To remove OneCLI entirely and rely on `.env` credentials, use `/use-native-credential-proxy`.
