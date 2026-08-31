# gh-mcp_fork

Working fork of [shuymn/gh-mcp](https://github.com/shuymn/gh-mcp).

GitHub CLI extension that launches official `github-mcp-server` with existing `gh` credentials (no manual PAT).

## Sync upstream

```bash
git remote add upstream https://github.com/shuymn/gh-mcp.git
git fetch upstream
git merge upstream/main
```

Or reinstall: `gh extension install shuymn/gh-mcp`

## MCP config

```json
{
  "github": {
    "command": "gh",
    "args": ["mcp"]
  }
}
```

## P0 set

Part of timerloggedout-spec MCP expansion: `gh-aw_fork`, `gh-aw-mcpg_fork`, `gh_mcp_server_fork`, `termux-mcp`, `android-mcp`, `agentix_fork`.
