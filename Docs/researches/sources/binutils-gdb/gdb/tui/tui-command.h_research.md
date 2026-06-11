# Research: sources/binutils-gdb/gdb/tui/tui-command.h

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-command.h`
Declares `tui_cmd_window`, the command/input pane type. It mixes `tui_noscroll_window`, `tui_nobox_window`, and `tui_always_visible_window`, overrides `name`, `resize`, and `min_height`, and tracks `start_line`, which the readline/TUI I/O layer uses to redisplay the editable command line. Its integration role is special-case UI behavior: always present, unboxed, and content-preserving unlike source/data windows. Study note: `min_height` depends on `max_height`, so layout pressure can shrink this window more aggressively than ordinary windows.
