# Research: sources/binutils-gdb/sim/testsuite/cris/c/rtsigsuspend1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/rtsigsuspend1.c`
Direct `syscall(SYS_rt_sigsuspend, 1, 2)` with expected simulator abort on invalid arguments, or `ENOSYS` if configured. Integration role is argument-decoding coverage for an unsupported signal syscall.
