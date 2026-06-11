# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/nsdecl.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsdecl.cc`
Purpose: large `using`-declaration/import testcase. Symbols/deps: globals `a`..`z`, namespace `A` importing each with `using ::name`, then file-scope `using A::name` and `using namespace A`. Role/risks/notes: built to stress duplicate visibility and declaration chains.
