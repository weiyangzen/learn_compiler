# Research: sources/binutils-gdb/gdb/tui/tui-winsource.c

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/tui/tui-winsource.c`
Implements the runtime behavior of source/disassembly TUI windows: locating `main`, copying/rendering styled source lines, pad-backed horizontal scrolling, breakpoint/execution markers, and refresh/refill paths. Key entry points are `tui_display_main`, `tui_update_source_windows_with_addr/line`, `tui_copy_source_line`, and `tui_source_window_base` methods like `update_source_window*`, `show_source_content`, `validate_scroll_offsets`, `update_breakpoint_info`, and `update_exec_info`; dependencies span symtabs/frames/breakpoints plus curses/TUI helpers, and the main risks are pad allocation failure, subtle ANSI-skip width accounting, and redraw churn when style or breakpoint state changes.
