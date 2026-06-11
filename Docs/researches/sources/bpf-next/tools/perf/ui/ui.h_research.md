# Research: sources/bpf-next/tools/perf/ui/ui.h

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/ui.h`
Purpose: shared UI subsystem interface and global state declarations.

Important symbols/configuration: exposes `ui__lock`, `perf_gtk_handle`, `use_browser`, frontend lifecycle (`setup_browser`, `exit_browser`, `ui__init`, `ui__exit`), resize refresh, and SIGWINCH masking helpers.

Dependencies/integration: central header used across TUI/GTK/common UI code.

Risks: several globals are process-wide mutable state.

Study notes: this is the top-level UI contract.
