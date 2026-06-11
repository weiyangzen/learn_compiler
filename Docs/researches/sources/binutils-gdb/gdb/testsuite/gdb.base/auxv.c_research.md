# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/auxv.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/auxv.c`
Purpose: core-dump generator used for auxv/corefile inspection tests. Important symbols are globals in data/BSS/RO sections, `func1`, `func2`, and `ABORT`; integration role is producing a controlled crash with visible stack/data state, and `USE_RLIMIT` optionally forces unlimited core size.
