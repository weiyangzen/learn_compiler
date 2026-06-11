# Research: sources/binutils-gdb/gdb/tui/tui-status.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-status.h`
Declares `tui_status_window` and the public refresh helpers `tui_show_status_content` and `tui_show_frame_info`. The window is a no-focus, no-scroll, one-line, no-box component whose only custom behavior is `rerender`. Integration role is straightforward: other TUI code updates status through the helper functions, not by mutating the window directly. The header is small, but it marks the status bar as a distinct window type in the layout system.
