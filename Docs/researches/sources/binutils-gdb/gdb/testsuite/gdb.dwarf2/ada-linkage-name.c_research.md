# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-linkage-name.c

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/ada-linkage-name.c`
Purpose: simple two-function C program used with Ada-oriented linkage-name tests. `first` and `second` each export asm labels and are both called from `main`.
Important symbols/configuration: `first_label`, `second_label`, `main_label`. Dependencies/integration: GDB can compare source names, linkage names, and call sites against synthetic DWARF or symbol expectations. Risks/study notes: signatures are identical, which helps isolate naming/linkage behavior from type differences.
