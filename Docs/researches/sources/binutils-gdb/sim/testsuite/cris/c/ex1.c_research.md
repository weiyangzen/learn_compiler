# Research: sources/binutils-gdb/sim/testsuite/cris/c/ex1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/ex1.c`
pthread-based thread-creation and join smoke test derived from old glibc examples, with comments warning output is libc-version-sensitive. It integrates higher-level libc threading on top of simulator Linux syscall support, so failures here can come from many lower layers.
