# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/expand-sals.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/expand-sals.cc`
Purpose: source-and-line expansion testcase with multiple matching locations. Symbols/deps: `func()`, `global_x`, class `A` calling `func()` in its ctor, and subclass `B`. Role/risks/notes: `A` and `B` create duplicate line instances without changing the function name, which is the key property.
