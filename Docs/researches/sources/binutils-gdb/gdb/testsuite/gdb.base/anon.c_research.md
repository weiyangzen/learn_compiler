# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/anon.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/anon.c`
Purpose: testcase for anonymous unions/bitfields nested inside a struct member. Important type is `struct outer`; integration role is to let GDB resolve anonymous field access like `val.data.six` after `memset` initialization.
