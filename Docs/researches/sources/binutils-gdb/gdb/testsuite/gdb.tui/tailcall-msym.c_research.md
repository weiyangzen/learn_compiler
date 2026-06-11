# Research: sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-msym.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-msym.c`
Purpose: similar tailcall symbol-overlap test using manually added minimal symbols rather than custom DWARF. Important symbols: `global_var`, `callee`, `caller`, comment about fake `dummy_func`. Dependencies/role: provides code after the call so an overlapping synthetic symbol can cover that range. Risks/study notes: all tailcall complexity comes from external symbol injection, not source logic.
