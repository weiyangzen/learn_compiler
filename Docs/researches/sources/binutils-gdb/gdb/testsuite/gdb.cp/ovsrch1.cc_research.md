# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch1.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch1.cc`
Purpose: driver TU for overload-search tests. Symbols/deps: includes `ovsrch.h`, defines `A::stop_here` and `A::B::stop_here_too`, uses `using namespace A`, allocates `outer`, and calls `p->foo()`. Role/risks/notes: sets up namespace context and call sites.
