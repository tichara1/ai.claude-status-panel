# Changelog

## 1.4.0

### Added
- SETTINGS pane with CLAUDE.md, RULES, MEMORY, HOOKS and MODS tables; click a file to preview it as Markdown.
- SETTINGS and MCP buttons on the cache row.
- Enterprise money block on two rows.
- Push on `↑n`: two clicks within 5 s run a plain `git push`.
- `network.hosts` in `plugin.json`.

### Fixed
- A subagent's turn no longer leaves the panel "working", which blocked keep-alive and kept redrawing.
- Session start no longer waits on git, gh and the network; timers start first.
- Subagent turns no longer refresh git and settings; spawning a subagent no longer waits for agent colours.
- `/clear` and resume reset the cache countdown, costs, subagents and call counts.
- Keep-alive switches off when a request touches no cache instead of retrying every second.
- Cache TTL follows the TTL the requests actually write (5 min or 1 h); 5-minute writes are priced ×1.25, 1-hour writes ×2.
- Monthly spend no longer double-counts across a month boundary, `/login` or `/clear`.
- The Enterprise money row no longer compares a USD estimate with a limit in the account's currency.
- The settings pane redraws once a minute; narrow panes no longer produce negative column widths.
- Tests pass on macOS and Linux.
