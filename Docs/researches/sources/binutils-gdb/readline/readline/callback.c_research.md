# Research: sources/binutils-gdb/readline/readline/callback.c

Source group: `group-000586-7776d4c3576d`
Grouped report: `Docs/researches/groups/group-000586-7776d4c3576d_research.md`

## `sources/binutils-gdb/readline/readline/callback.c`
- Purpose: provides the callback/event-loop integration API so applications can drive readline incrementally from `select`/poll style loops instead of blocking in `readline()`.
- Important symbols: `rl_callback_handler_install`, `rl_callback_read_char`, `rl_callback_handler_remove`, `rl_callback_sigcleanup`, `rl_persistent_signal_handlers`, `_rl_callback_func`, and `_rl_callback_data`.
- State handling: `rl_callback_read_char` is a dispatcher over many readline internal states (`RL_STATE_ISEARCH`, `RL_STATE_NSEARCH`, `RL_STATE_VIMOTION`, `RL_STATE_NUMERICARG`, `RL_STATE_MULTIKEY`, callback sub-functions). It preserves `_rl_top_level` with `setjmp`/`sigsetjmp` and handles timeout longjmps.
- Dependencies: gated by `READLINE_CALLBACKS`; relies on readline internals like `readline_internal_setup`, `readline_internal_teardown`, redisplay hooks, signal setup/clear, and internal callback contexts (`_rl_iscxt`, `_rl_argcxt`, `_rl_kscxt`, etc.).
- Integration role: bridges external event loops with the normal readline state machine while trying to limit when readline owns the terminal and signal handlers.
- Risks: signal ownership is subtle, especially with `rl_persistent_signal_handlers`; recursive self-calls in `rl_callback_read_char` when pending input exists can deepen stack; missing handler is treated as fatal via `abort()`; cleanup correctness depends on matching `RL_STATE_*` cases in both dispatcher and `rl_callback_sigcleanup`.
- Study notes: the lifecycle is `install -> repeated read_char -> line callback -> optional auto-rearm -> remove`. Compare signal behavior when `rl_persistent_signal_handlers` is `0` versus nonzero.
