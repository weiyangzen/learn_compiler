# Research: sources/binutils-gdb/gdb/terminal.h

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/terminal.h`
Purpose: public terminal/session interface for GDB tty management. Important symbols: `new_tty_prefork`, `new_tty`, `new_tty_postfork`, inferior state copy/swap helpers, `create_tty_session`, stdin serial init, initial tty snapshot APIs, and `scoped_restore_tty_state` with nullable `serial_ttystate m_ttystate`; dependencies are `serial.h`, `pid_t`, and forward-declared `inferior`. Integration/risk/study: this is the boundary between inferior launch/session code and tty-state preservation; main risks are state lifetime/null save failures and call-order sensitivity around fork/readline/ncurses, plus Win32-only binary mode behind `USE_WIN32API`.
