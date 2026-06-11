# Research: sources/binutils-gdb/gdb/testsuite/gdb.ada/ptype_union.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/ptype_union.c`
Purpose: supplies union/struct layouts for type-printing tests. Important symbols: unions `a` and `b`, struct `s`, and global `global`; dependencies are standard C data layout rules. Integration/risk/study: useful for verifying `ptype` formatting of nested unions inside structs; risk is negligible because there is no runtime use.
