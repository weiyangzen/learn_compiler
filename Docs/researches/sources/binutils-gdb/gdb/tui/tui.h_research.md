# Research: sources/binutils-gdb/gdb/tui/tui.h

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/tui/tui.h`
Small public header for TUI state and entry points. It exposes debug macros, `tui_win_type`, activation/status APIs (`tui_enable`, `tui_disable`, `tui_is_window_visible`, `tui_show_assembly`, `tui_get_command_dimension`), and key-mode state; integration role is as the narrow external contract for other GDB subsystems, with low direct risk beyond global-state coupling.
