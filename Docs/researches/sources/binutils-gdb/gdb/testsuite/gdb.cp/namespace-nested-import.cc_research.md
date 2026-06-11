# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace-nested-import.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace-nested-import.cc`
Purpose: nested namespace import testcase. Symbols/deps: `A::B::C::x` and `main()` with `using namespace A::B` then `return C::x`. Role/risks/notes: concise example of imported outer scope plus qualified inner access.
