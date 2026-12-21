# MV Travel MCP Server

MCP server giving AI assistants access to the MV Travel (formerly MountVacation) accommodation API.
**It is in production with real users** — treat every change as a production change.

## Working state

This repository's working state lives in The Curator (project `projects/mv-travel-mcp`, see
`.curator-project`). Make your first action of every session, before you read code or run
anything, a call to the my-curator MCP tool `get_project_context` with project "mv-travel-mcp",
and call it again when the user says continue or resume. Follow the agent instructions it
returns: they say how to read the brief and handoff and how to save. If the my-curator
tools are missing, tell the user to open The Curator: Setup › Connect your AI agent.

## Production rules (summary — the Curator brief is authoritative)

- Orchestrate: do simple tasks directly; delegate real work to Haiku → Sonnet → Opus; complex audits may go to Fable.
- Always audit before pushing anything to production.
- Never `git push` to `main` or deploy a Worker without the owner's explicit approval in the current session.
- Production = two Workers with identical code: `mv-travel-mcp` (mv-travel-mcp.talirezun.com) and the legacy alias `mountvacation-mcp-final`, which old client scripts hardcode and which must never be removed.
- Deploy only with `npm run deploy` (in `cloudflare-workers/`), which deploys both Workers.
- Run a regression search set locally with `wrangler dev` before any deploy.
- Roll back per Worker with `npx wrangler rollback <version-id> --name <worker>`.
- Two production surfaces: the Cloudflare Workers (`cloudflare-workers/`) and the client scripts in `server-versions/`, which users download from `main` — so a push to `main` is a release.
- The one-line installer (`install/`) is public the moment it lands on `main`. It pins the client scripts to a release tag + SHA-256 (`CLIENT_TAG`/`SHA256` in `install/install.js`): every client-script release must tag the new version and bump those constants, then run `bash install/test/run-tests.sh`. Test the installer only with a sandboxed `HOME`, never against real client configs.
- Keep `mountvacation` identifiers (tool names, `MOUNTVACATION_API_KEY`, the `X-MountVacation-API-Key` header, script file names, the legacy Worker name) unchanged; only user-facing prose uses the "MV Travel" brand.
