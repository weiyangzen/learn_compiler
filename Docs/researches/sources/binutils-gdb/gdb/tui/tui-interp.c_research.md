# Research: sources/binutils-gdb/gdb/tui/tui-interp.c

Source group: `group-000396-29a7bdaa25fe`
Grouped report: `Docs/researches/groups/group-000396-29a7bdaa25fe_research.md`

## `sources/binutils-gdb/gdb/tui/tui-interp.c`
Defines the TUI interpreter as a CLI-derived interpreter that initializes curses/readline integration and toggles TUI mode on resume/suspend. `tui_interp` overrides `do_init`, `resume`, `suspend`, `exec`, and `interp_ui_out`; `INIT_GDB_FILE` registers the interpreter and aliases console startup to `INTERP_TUI`, while `tui_start_enabled` preserves startup intent. Dependencies include interpreter factories, readline setup, TUI window/I/O initialization, and global UI objects. Risks are mostly lifecycle-related: curses must only be initialized when stdout is a tty, and `exec` deliberately hard-errors because command execution should flow through normal CLI handling.
