# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/call-sc.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-sc.c`
Purpose: generic scalar-call testcase parameterized by typedef `T`, allowing many build variants for different scalar return/argument types. Important symbols are globals `foo`, `L`, `init`, and functions `fun`, `Fun`, and `zed`; the infinite loop repeatedly calls `fun` so `advance fun` always occurs after state reset.
