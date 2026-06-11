# Research: sources/binutils-gdb/gas/testsuite/gas/pdp11/absreloc.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pdp11/absreloc.s`
Purpose: PDP-11 test for absolute operands used with relocatable addressing modes. Symbols/config: assignment `aref = 20`, label `start`, `tst` with symbol, immediate, deferred absolute, and numeric forms. Integration role: validates assembler distinction between absolute values and relocatable symbols in mode encoding. Risks/study: `@$` and bare literals are the key syntax points.
