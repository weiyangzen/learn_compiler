# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mapshort.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mapshort.s`
Purpose: mapping-symbol behavior with short data items inside mixed ARM/Thumb code. Important symbols/config: `.code 32/16`, `nop`, `.long/.short/.byte`, branch, labels `foo/bar`, data section `wibble`. Dependencies: code/data mapping granularity in mixed-width instruction streams. Integration role: stress test for dense alternation of code and data. Risks/study: short data between Thumb instructions is the main edge.
