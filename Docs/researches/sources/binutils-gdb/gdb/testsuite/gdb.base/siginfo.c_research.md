# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo.c`
Purpose: portable signal-info fixture with and without `SA_SIGINFO`. It installs a `SIGVTALRM` handler, arms a one-shot virtual timer with `setitimer`, and spins on volatile `done` until the handler sets it. Study note: compile-time branching allows the same test to cover old targets lacking `SA_SIGINFO`.
