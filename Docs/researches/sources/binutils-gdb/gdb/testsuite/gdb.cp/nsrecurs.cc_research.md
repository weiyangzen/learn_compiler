# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/nsrecurs.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsrecurs.cc`
Purpose: recursive/self-import namespace testcase. Symbols/deps: chained `using namespace` through `A/B/C`, self-using `namespace D`, nested unnamed namespaces, and aliases `FE/GF`. Role/risks/notes: intentionally odd constructions like `using namespace D;` inside `D` are the point.
