# Research: sources/binutils-gdb/readline/readline/signals.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/signals.c`
- Purpose: Readline-owned signal handling, cleanup, restoration, and special-char echo behavior.
- Important symbols: public `rl_set_signals`, `rl_clear_signals`, `rl_cleanup_after_signal`, `rl_reset_after_signal`, `rl_free_line_state`, `rl_pending_signal`, `rl_check_signals`, `rl_echo_signal_char`; globals `rl_catch_signals`, `rl_catch_sigwinch`, `_rl_caught_signal`.
- Dependencies: `signal.h`, platform signal APIs, `readline.h`, `history.h`, `rlprivate.h`; `HANDLE_SIGNALS` gates most logic.
- Integration role: installs temporary handlers around interactive reads, defers real work by setting `_rl_caught_signal`, and later coordinates terminal cleanup, input state reset, resize handling, and re-raising signals to the app.
- Risks: mixture of async signal handlers and deferred processing is subtle; uses many globals instead of `sig_atomic_t`-clean data structures; signal disposition preservation/restoration differs by POSIX/BSD/System V capabilities; SIGWINCH is handled specially and not re-raised.
- Study notes: `_rl_signal_handler` is the safe deferred path used by `RL_CHECK_SIGNALS`; `_rl_handle_signal` is the important cleanup-and-reraise routine.
