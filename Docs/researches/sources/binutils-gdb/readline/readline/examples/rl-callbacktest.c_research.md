# Research: sources/binutils-gdb/readline/readline/examples/rl-callbacktest.c

Source group: `group-000588-8b0628fb2990`
Grouped report: `Docs/researches/groups/group-000588-8b0628fb2990_research.md`

## `sources/binutils-gdb/readline/readline/examples/rl-callbacktest.c`
Purpose: canonical callback-interface event loop example.

Important symbols/configuration:
- `rl_callback_handler_install(prompt, cb_linehandler)` installs the callback.
- Main loop uses `select` on `fileno(rl_instream)` and then `rl_callback_read_char()`.
- `sighandler` sets `sigwinch_received`; loop calls `rl_resize_terminal()` when needed.
- Exit is driven by EOF or input `"exit"`.

Dependencies:
- Readline callback API, history API, POSIX `select`, `signal`, `errno`.

Integration role:
- Demonstrates how to use Readline in an application-owned event loop with basic SIGWINCH handling.

Risks:
- Uses old `signal()` API and a non-`sig_atomic_t` global flag for signal communication.
- `extern int errno;` is legacy and unnecessary with modern headers.
- Loop handles only stdin readiness; no multiplexing example beyond the Readline fd.

Study notes:
- Simpler and cleaner than `excallback.c`; better first callback example.
- The explicit `rl_callback_handler_remove()` on exit is part of terminal cleanup.
