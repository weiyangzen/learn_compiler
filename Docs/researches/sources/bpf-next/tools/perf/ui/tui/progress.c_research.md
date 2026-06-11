# Research: sources/bpf-next/tools/perf/ui/tui/progress.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/tui/progress.c`
Purpose: TUI progress-bar backend.

Important symbols/configuration: `__tui_progress__init`, `get_title`, `tui_progress__update`, `tui_progress__finish`, and `tui_progress__init`. It draws a centered boxed progress bar with S-Lang.

Dependencies/integration: depends on `use_browser`, screen dimensions, `ui__lock`, `ui__refresh_dimensions`, and `ui_progress__ops`.

Risks: only active when browser mode is enabled; assumes terminal geometry and simple proportional bar math.

Study notes: complements generic throttling logic in `ui/progress.c`.
