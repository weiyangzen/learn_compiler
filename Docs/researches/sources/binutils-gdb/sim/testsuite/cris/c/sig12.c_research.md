# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig12.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig12.c`
Threaded negative `kill` test: sending `SIGBUS` to `getpid()-1` must fail with `ESRCH`, and the spawned thread must still join cleanly. Role is error handling without collateral process damage.
