# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.c`
Purpose: frame-selection testcase with a simple nested call chain and a by-value struct parameter. `func_a` receives `struct foo obj`, then the chain descends to `func_d`; integration role is to let GDB inspect frames/arguments while the companion Python pretty-printer may invalidate cached frames.
