# Research: sources/bpf-next/tools/perf/ui/tui/helpline.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/tui/helpline.c`
Purpose: S-Lang/TUI helpline backend.

Important symbols/configuration: `ui_helpline__last_msg`, `tui_helpline__set`, `tui_helpline__push`, `tui_helpline__show`, `tui_helpline_fns`, and `ui_helpline__init()`.

Dependencies/integration: writes to the last terminal row using S-Lang; synchronized with `ui__lock`.

Risks: static `backlog` and globals are shared state; only newline-terminated messages flush through `show()`.

Study notes: unlike GTK, `pop()` is effectively no-op and push overwrites the bottom line immediately.
