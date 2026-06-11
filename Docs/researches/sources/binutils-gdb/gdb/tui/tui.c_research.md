# Research: sources/binutils-gdb/gdb/tui/tui.c

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/tui/tui.c`
Owns TUI mode lifecycle and readline integration: activation/deactivation, deferred ncurses setup, keymap installation, single-key command dispatch, and layout/window switching commands. Central globals are `debug_tui`, `tui_active`, `tui_finish_init`, `tui_current_key_mode`, and `tui_commands`; dependencies include readline, curses, interpreters, terminal state, TUI layout/status/window modules, and the main risks are terminal-state mismatches, exception handling inside readline callbacks, and activation constraints when not running under the TUI interpreter or a capable terminal.
