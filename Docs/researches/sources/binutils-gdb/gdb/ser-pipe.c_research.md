# Research: sources/binutils-gdb/gdb/ser-pipe.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-pipe.c`
Purpose: Unix pipe transport that runs a child command behind the `"pipe"` serial interface.

Important symbols: `pipe_state` stores child `pid`; `pipe_open` creates data and stderr socketpairs, forks via `vfork`, rewires child stdin/stdout/stderr, execs the user shell with `-c`, and stores the parent ends in `scb->fd` and `scb->error_fd`; `pipe_close` attempts graceful child shutdown with timeout then `SIGTERM`; `gdb_pipe` creates a generic local socketpair-backed pipe; `pipe_ops` registers the backend.

Dependencies: `ser-base.h`, `ser-unix.h`, `gdb_vfork.h`, socketpair helpers, signal handling, shell lookup (`get_shell`), fd cleanup (`close_most_fds`), timeout waiting helpers.

Integration role: supports `target remote |command` style workflows and generic serial-pipe creation on Unix-like hosts.

Risks: function signature `pipe_open` is `void`, but the `#if !HAVE_SOCKETPAIR` branch does `return -1;`, which is a visible oddity and suggests preprocessor-only dead-path handling; child lifecycle management is best-effort; global `SIGPIPE` is ignored process-wide.

Study notes: stderr side-channel forwarding is important because `ser-base.c` knows how to consume `error_fd`.
