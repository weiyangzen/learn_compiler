# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-line-number-zero.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-line-number-zero.c`
This source provides two nearly identical functions, `bar1` and `bar2`, each calling `foo` multiple times between labeled points, plus a labeled `main`. It integrates as address scaffolding for line-table tests involving line number zero entries or transitions around repeated calls. Important symbols are `bar1_label[_2.._5]`, `bar2_label[_2.._5]`, and `main_label`. Study note: the repeated structure helps compare debugger behavior across two similar call sequences.
