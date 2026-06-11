# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sigchld.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigchld.c`
Purpose: verify that inferior startup does not leave `SIGCHLD` blocked. `main` reads the current signal mask with `sigprocmask`, then returns `0` if `SIGCHLD` is not blocked and `1` otherwise. Study note: tiny but high-signal for startup environment correctness.
