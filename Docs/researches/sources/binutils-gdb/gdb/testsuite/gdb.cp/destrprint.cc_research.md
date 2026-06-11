# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/destrprint.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/destrprint.cc`
Purpose: destructor-time object printing testcase. Symbols/deps: polymorphic `Base` with a breakpoint in `~Base()`, derived `Derived`, and a stack object in `main()`. Role/risks/notes: no complex behavior; object state during destruction is the point.
