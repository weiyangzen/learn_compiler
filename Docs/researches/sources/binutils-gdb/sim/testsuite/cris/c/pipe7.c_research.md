# Research: sources/binutils-gdb/sim/testsuite/cris/c/pipe7.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/pipe7.c`
Minimal bad-pointer test for `pipe(NULL)` expecting `-1/EFAULT`. It exists purely to ensure syscall argument validation reaches user space as an errno instead of crashing.
