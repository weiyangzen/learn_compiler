# Research: sources/binutils-gdb/sim/testsuite/cris/c/sig5.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/sig5.c`
Single-thread uncaught `SIGBUS` test via `kill(getpid(), SIGBUS)` expecting “Unimplemented signal: 7” termination. It probes simulator signal delivery gaps.
