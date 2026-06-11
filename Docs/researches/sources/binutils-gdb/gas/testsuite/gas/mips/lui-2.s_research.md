# Research: sources/binutils-gdb/gas/testsuite/gas/mips/lui-2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/lui-2.s`
Purpose: negative `lui` test for expressions that fail later in assembly, such as symbol differences and division. Integration role is specifically late-stage expression validation, complementing `lui-1.s`; risk is phase-order regressions in error reporting.
