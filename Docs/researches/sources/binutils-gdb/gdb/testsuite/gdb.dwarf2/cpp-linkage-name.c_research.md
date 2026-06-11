# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/cpp-linkage-name.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/cpp-linkage-name.c`
Purpose: C source for C++-linkage-name style tests centered on a volatile anonymous struct object. `main` returns `global_var.x + global_var.y` and emits `main_label`.
Important symbols/configuration: anonymous `volatile struct { int x; int y; } global_var;`. Dependencies/integration: debug info likely assigns alternate linkage/name metadata to the variable/type. Risks/study notes: volatile prevents some optimization of field reads, helping preserve debuggable accesses.
