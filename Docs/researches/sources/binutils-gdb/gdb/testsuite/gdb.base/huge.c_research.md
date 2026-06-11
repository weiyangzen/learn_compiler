# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/huge.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/huge.c`
Allocates two enormous static arrays `a` and `b` sized by `CRASH_GDB` and copies one to the other with `memcpy`. Integration role is stress-testing GDB reads of very large target objects; risk is high memory footprint and build/runtime limits.
