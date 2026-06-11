# Research: sources/binutils-gdb/sim/testsuite/cris/c/rtsigprocmask1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigprocmask1.c`
Threaded unsupported-syscall argument test: creates a pthread, then calls `pthread_sigmask` with an invalid `how` value and expects simulator termination on `rt_sigprocmask`. Study notes are the explicit `-pthread` build flag and the distinction that `pthread_sigmask` returns error codes directly, not via `errno`.
