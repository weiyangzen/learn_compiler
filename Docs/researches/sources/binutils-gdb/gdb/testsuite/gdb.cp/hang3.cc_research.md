# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/hang3.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang3.cc`
Purpose: incomplete-type sibling TU for the hang regression. Symbols/deps: `const struct B *const_B_ptr` without defining global `B`, plus `var_in_hang3` and `dummy3()`. Role/risks/notes: stresses incomplete-type handling across CUs.
