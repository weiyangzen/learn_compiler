# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/map-to-same-line.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/map-to-same-line.c`
Purpose-built line-table stress test: inline asm exports labels (`line1`…`line8`) while each C line contains multiple assignments on one source line. Integration role is verifying that forward/reverse stepping treats a line as a whole despite multiple DWARF entries for the same line.
