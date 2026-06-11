# Research: sources/bcc/tests/cc/utils.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/utils.cc`
- Purpose: simple shell-command helper used by tests to scrape tool output.
- Important symbols/config: `int cmd_scanf(const char *cmd, const char *fmt, ...)` wraps `popen`, `vfscanf`, `pclose`.
- Dependencies: stdio/varargs.
- Integration role: supports readelf/nm/pgrep-driven assertions in USDT and symbol tests.
- Risks/study notes: no robust error checking on `vfscanf` result; shell-based parsing makes tests dependent on host tool output stability.
