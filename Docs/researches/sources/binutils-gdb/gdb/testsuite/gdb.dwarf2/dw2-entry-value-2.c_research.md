# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-entry-value-2.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-entry-value-2.c`
This is a tiny source for entry-value testing: global `var`, static `bar(int *p)` marked with `bar_label`, and `main` passing `&var` after `main_label`. Integration role is to provide a pointer argument whose entry value can be reconstructed from DWARF or call-site metadata. There are no real dependencies beyond the labels consumed by test machinery. Study note: `bar` is empty, so only argument materialization matters.
