# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/hang2.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang2.cc`
Purpose: defines the global `struct B` referenced in `hang.H`. Symbols/deps: global `var_in_b` and `dummy2()`. Role/risks/notes: pairs with `hang3.cc` to keep the global `B` incomplete in one TU and complete in another.
