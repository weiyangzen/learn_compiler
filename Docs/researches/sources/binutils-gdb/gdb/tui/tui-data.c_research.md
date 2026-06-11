# Research: sources/binutils-gdb/gdb/tui/tui-data.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-data.c`
Holds global TUI window state and several generic `tui_win_info` helpers. It owns `tui_win_list`, terminal dimensions, focus state, and resize flags; it also implements focus cycling (`tui_next_win`, `tui_prev_win`) and basic rendering helpers like `set_title`, `center_string`, `display_string`, and default `rerender`. Dependencies are curses plus the global `tui_windows` layout-order vector declared elsewhere, so this file is shared infrastructure for most TUI modules. Risks are reliance on global mutable state and assertions that the current window exists in `tui_windows`, which makes ordering/lifecycle bugs visible as hard failures.
