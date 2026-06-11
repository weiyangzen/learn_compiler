# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size.cc`
Purpose: array-of-polymorphic-type fixture whose element type is only forward-complete in another TU. It includes [`stub-array-size.h`](/home/sansha/Github/learn_compiler/sources/binutils-gdb/gdb/testsuite/gdb.cp/stub-array-size.h), defines `A a[10]`, and has trivial `main`. Study note: the debugger-relevant edge is recovering full array size when the class initially looks stub-like.
