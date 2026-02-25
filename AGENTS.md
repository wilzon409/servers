# AGENTS.md

## Cursor Cloud specific instructions

This is a monorepo of independent MCP (Model Context Protocol) reference servers. There are 4 TypeScript packages and 3 Python packages, each in `src/<name>/`.

### Overview

| Package | Language | Tests | Type Check | Lint |
|---|---|---|---|---|
| everything | TypeScript | none | `tsc` (via build) | — |
| filesystem | TypeScript | `npm test` (vitest) | `tsc` (via build) | — |
| memory | TypeScript | `npm test` (vitest) | `tsc` (via build) | — |
| sequentialthinking | TypeScript | `npm test` (vitest) | `tsc` (via build) | — |
| fetch | Python | none | `uv run pyright` | `uv run ruff check .` |
| git | Python | `uv run pytest` | `uv run pyright` | `uv run ruff check .` |
| time | Python | `uv run pytest` | `uv run pyright` | `uv run ruff check .` |

### TypeScript packages

- Root `npm install` installs all TS workspaces. Root `npm run build` builds all TS packages.
- Tests: `npm test --workspaces --if-present` from root, or `npm test` from individual `src/<pkg>` dirs.
- CI uses Node 22. The VM already has Node 22 via nvm.

### Python packages

- Each Python package is independent with its own `pyproject.toml`, `uv.lock`, and `.python-version`.
- Install deps per-package: `cd src/<pkg> && uv sync --frozen --all-extras --dev`
- `uv` must be on PATH (installed at `$HOME/.local/bin/uv`). Add `$HOME/.local/bin` to PATH if not present: `export PATH="$HOME/.local/bin:$PATH"`.
- The time package has pre-existing pyright errors (10 errors); these are in the main branch, not regressions.

### Running an MCP server

MCP servers communicate via stdio by default. To test interactively via HTTP, use the "everything" server's Streamable HTTP transport:

```sh
cd /workspace
node src/everything/dist/streamableHttp.js
# Listens on port 3001 at /mcp endpoint
```

You can then interact via curl using JSON-RPC over HTTP. Send an `initialize` request first, capture the `mcp-session-id` header, and use it for subsequent requests.

### Gotchas

- Python packages are NOT part of the npm workspace graph. They must be built/tested independently with `uv`.
- When running `uv run pyright`, npm TAR_ENTRY_ERROR warnings appear during first-time pyright cache setup; these are harmless and do not affect type checking results.
