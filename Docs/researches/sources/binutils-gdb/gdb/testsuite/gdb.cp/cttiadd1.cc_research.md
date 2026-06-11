# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd1.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd1.cc`
Purpose: second TU that references template `add` without defining it locally. Symbols/deps: forward declaration `template<class T> T add(T,T);` and function `add1()`. Role/risks/notes: useful for testing debugger/template symbol lookup across compilation units.
