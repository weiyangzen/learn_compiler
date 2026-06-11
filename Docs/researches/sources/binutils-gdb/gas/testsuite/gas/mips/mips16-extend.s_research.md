# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-extend.s`
Purpose: direct test of `extend` immediate values from `0` through `0x7ff`, each followed by the same `addiu $16,$29,0`. Important config is `.set noreorder`; risk is range checking and correct attachment of each extension word to the following instruction.
