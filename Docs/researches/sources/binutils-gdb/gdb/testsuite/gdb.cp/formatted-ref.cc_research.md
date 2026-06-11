# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/formatted-ref.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/formatted-ref.cc`
Purpose: reference-argument formatting testcase. Symbols/deps: `Enum1`, `Struct1`, globals `s1/i1/e1`, and `f1(Struct1&, Enum1&, int&)`. Role/risks/notes: the breakpoint is inside `f1`; the test is about pretty-printing bound references, not computation.
