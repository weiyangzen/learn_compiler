# Research: sources/binutils-gdb/sim/testsuite/cris/c/clone1.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/clone1.c`
Thread/syscall regression using raw `clone`: child writes `"cba"` characters into a pipe in reverse order, parent reads them as `"a"` then `"bc"` and validates `wait4` status. It integrates clone, pipe I/O, and wait semantics in one compact Linux-thread emulation test.
