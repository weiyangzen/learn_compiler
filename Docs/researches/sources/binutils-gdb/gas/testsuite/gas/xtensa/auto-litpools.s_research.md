# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/auto-litpools.s`
Purpose: large-distance literal pool/relaxation test with explicit literals. Important symbols: `.literal .L0/.L1`, function `f`, `l32r` before and after `.rep 44000`. Dependencies/integration: stresses whether assembler inserts or reuses pools correctly over large code spans. Risks/study: classic long-range literal-load testcase.
