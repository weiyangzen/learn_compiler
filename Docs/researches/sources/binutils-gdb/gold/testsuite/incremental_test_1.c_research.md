# Research: sources/binutils-gdb/gold/testsuite/incremental_test_1.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/incremental_test_1.c`
Purpose: one input for basic incremental-link metadata. It defines global `a = -1` and function `t1(int b)` returning `a + b`; integration is to populate symbol/relocation tables the dump script later inspects. Study note: simple arithmetic keeps runtime irrelevant.
