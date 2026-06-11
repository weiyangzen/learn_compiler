# Research: sources/binutils-gdb/readline/readline/rltty.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/rltty.c`
- Purpose: terminal mode management for Readline, including prep/deprep, tty special-char binding, and flow-control helpers.
- Important symbols: public hooks `rl_prep_term_function`, `rl_deprep_term_function`; `rl_prep_terminal`, `rl_deprep_terminal`, `rl_tty_set_echoing`, `rl_tty_set_default_bindings`, `rl_tty_unset_default_bindings`, `_rl_disable_tty_signals`, `_rl_restore_tty_signals`.
- Dependencies: `rldefs.h`, `rltty.h`, `readline.h`, `rlprivate.h`, `ioctl`/termios/termio/sgtty APIs; behavior changes sharply by tty-driver macro.
- Integration role: bridges Readline’s line editor to the host terminal by switching into character-at-a-time mode, syncing tty chars with keymaps, enabling bracketed paste/keypad modes, and restoring normal settings on exit or signal.
- Risks: very platform-branch-heavy legacy code; correctness depends on tty driver detection and signal coordination; terminal-prepped state is global and non-reentrant; bracketed paste enable/disable emits escape sequences directly to `rl_outstream`.
- Study notes: `prepare_terminal_settings` is the main per-platform knob; watch how it cooperates with `signals.c` and how it updates `_rl_echoing_p`, `_rl_eof_char`, and special-key bindings.
