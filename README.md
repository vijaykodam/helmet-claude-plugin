# helmet-claude-plugin

Claude Code plugin for the [Helmet library CLI](https://github.com/vijaykodam/helmet). Manage Helmet (Helsinki capital region) library accounts from a Claude Code session — check loans, renew books, place and cancel holds, view fines, and search the catalog.

## Install

From inside a Claude Code session:

```
/plugin marketplace add vijaykodam/helmet-claude-plugin
/plugin install helmet@helmet
```

## Prerequisites

The skill wraps the `helmet` command-line tool. You need:

1. **Node.js 22+** and **npm** on PATH.
2. **The Helmet CLI installed globally**:
   ```bash
   npm install -g @helmet-ai/helmet
   ```
   (The skill will prompt to install it on first use if missing.)
3. **At least one library card configured**, registered once interactively in your own terminal:
   ```bash
   helmet login
   ```

## Supported surfaces

| Surface | Status |
|---|---|
| Claude Code (CLI, desktop app, IDE extensions) | Working |
| Claude Cowork | Plugin installs, but the skill needs local shell access to invoke the `helmet` binary — so it is a no-op in Cowork today. An MCP wrapper is planned for a future release; once shipped, this plugin will add a Cowork-compatible connector alongside the skill. |

## About this repo

This repo is a **release mirror** of the skill directory from the canonical helmet source repo at [github.com/vijaykodam/helmet](https://github.com/vijaykodam/helmet). Do not edit skill files here directly — updates arrive automatically via the helmet release workflow. File issues and send patches to the canonical repo.

- npm package: [`@helmet-ai/helmet`](https://www.npmjs.com/package/@helmet-ai/helmet)
- OpenClaw/clawhub skill: `helmet` (same SKILL.md, different ecosystem)

## License

MIT
