# Research: sources/binutils-gdb/gdb/tui/tui-command.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-command.c`
Defines command-window-specific resize behavior for the TUI. `tui_cmd_window::resize` intentionally avoids the base-class recreation path when possible so the underlying curses handle and its untracked contents survive moves/resizes; if `HAVE_WRESIZE` is present it resizes in place, otherwise it only moves the window. This is a narrow integration point between layout management and curses I/O preservation. The practical risk is stale or clipped command contents after resize because the window does not maintain a re-renderable model.
