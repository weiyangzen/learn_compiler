# Research: sources/binutils-gdb/gdb/tui/tui-win.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-win.c`
Provides general TUI window commands, resize handling, focus management, scrolling commands, border configuration, tab-width/compact-source settings, mouse/style toggles, and SIGWINCH integration. Important symbols include `tui_resize_all`, `tui_update_gdb_sizes`, `tui_set_focus_command`, `tui_set_win_size`, `parse_scrolling_args`, `tui_update_variables`, and the `INIT_GDB_FILE` block that registers `tui`/`layout`-adjacent commands and set/show variables. This file is the operational control layer above layout/data/I/O: it connects user commands and terminal changes to window objects. Risks are global-state heavy configuration, ambiguous partial window-name matching, and async resize logic that must stay consistent with both readline and curses.
