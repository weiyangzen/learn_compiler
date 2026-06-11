# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc-sysstep.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc-sysstep.c`
Purpose: SPARC testcase for single-stepping through system-call/signal boundaries. Important dependencies are `signal`, `kill`, `getpid`, and `SIGALRM`; study note is that the actual debug interest is around the signal delivery/return path, not the trivial C logic.
