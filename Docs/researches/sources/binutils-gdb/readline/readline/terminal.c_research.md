# Research: sources/binutils-gdb/readline/readline/terminal.c

Source group: `group-000592-443e5ac5351b`
Grouped report: `Docs/researches/groups/group-000592-443e5ac5351b_research.md`

## `sources/binutils-gdb/readline/readline/terminal.c`
- Purpose: terminal/termcap integration for Readline; discovers screen size, loads terminal capability strings, binds arrow-key escape sequences, and emits control sequences for cursor, bell, standout, region color, meta key, and keypad control.
- Important symbols/config: `rl_prefer_env_winsize`, `rl_change_environment`, `_rl_screenwidth/_rl_screenheight/_rl_screenchars`, `_rl_term_autowrap`, `_rl_enable_keypad`, `_rl_enable_meta`, the `_rl_term_*` capability globals, and `tc_strings[]` as the capability lookup table.
- Dependencies/integration: termcap APIs (`tgetent`, `tgetstr`, `tgetnum`, `tgetflag`, `tputs`), tty size APIs (`ioctl(TIOCGWINSZ)` plus OS-specific fallbacks), shell env helpers (`sh_get_env_value`, `sh_set_lines_and_columns`), and keymaps from emacs/vi mode. `rl_resize_terminal` and `rl_reset_terminal` feed redisplay and SIGWINCH handling.
- Risks/study notes: global mutable terminal state is platform-heavy and non-reentrant; `_rl_term_autowrap == 0` decrements effective width, which affects line math; “dumb” or failed termcap init falls back to partial behavior; study `_rl_get_screen_size`, `_rl_init_terminal_io`, and `bind_termcap_arrow_keys` together.
