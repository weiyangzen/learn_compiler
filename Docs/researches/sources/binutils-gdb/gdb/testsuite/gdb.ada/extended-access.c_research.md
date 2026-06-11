# Research: sources/binutils-gdb/gdb/testsuite/gdb.ada/extended-access.c

Source group: `group-000367-ff05732dcf14`
Grouped report: `Docs/researches/groups/group-000367-ff05732dcf14_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ada/extended-access.c`
Purpose: builds a concrete C layout for Ada extended-access/pointer-to-array debugging. Important symbols: `array_data`, `struct bounds`, `struct extended_access_ptr` with `int (*P_ARRAY)[]`, and initialized global `the_array`; dependencies are plain C layout rules. Integration/risk/study: useful for validating how GDB interprets fat-pointer-like structures and external bounds; main study point is the distinction between array storage and separately carried logical lower/upper bounds.
