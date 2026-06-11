# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/missing-line-table.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/missing-line-table.c`
Provides `foo`, `main`, and multiple labels (`foo_label`, `main_label`, `main_label_2`) with comments marking logical lines `L1`-`L3`. Integration role is to support a test where some line-table data is intentionally absent or partial; the labels bound breakpoints/PCs even when line entries are missing.
