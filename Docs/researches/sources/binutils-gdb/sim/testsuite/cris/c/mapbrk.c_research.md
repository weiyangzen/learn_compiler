# Research: sources/binutils-gdb/sim/testsuite/cris/c/mapbrk.c

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mapbrk.c`
Malloc/free sanity test allocating several differently sized blocks, including megabyte-scale ones, then freeing and reallocating. Its integration role is indirect coverage of `brk`, `mmap2`, and `munmap` behavior through libc allocation.
