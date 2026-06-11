# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/abstract-origin.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/abstract-origin.cc`
C++ constructor test where `A::A(int)` creates a static pointer initialized from `new int(i)` and calls `f(problem)` at `break-here`. This is aimed at DWARF abstract-origin handling for constructor parameters and locals. Dependencies are normal C++ allocation; risk is debug-info attribution for inlined/abstract-origin variables.
