# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang1.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang1.cc`
Purpose: partial-symbol mangling/hash-lookup regression, first CU. Symbols/deps: local definition of `struct s`, `s::method1`, `main()` calling `method1` and `method2`, and a huge set of globals to force nontrivial symtab hashing. Role/risks/notes: comments explain why the struct must not be moved to a header.
