# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang2.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang2.cc`
Purpose: companion CU for the partial-symbol mangling regression. Symbols/deps: local definition of `struct s`, implementation of `s::method2()` using `printf`, and another huge global set. Role/risks/notes: matching-but-separate struct definitions across CUs are intentional for symbol-table lookup behavior.
