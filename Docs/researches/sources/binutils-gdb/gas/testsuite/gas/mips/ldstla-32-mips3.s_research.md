# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-mips3.s`
Purpose: boundary-value test for `ld/sd/lw/sw/la` under `.set mips3`, focusing on sign-extended 32-bit constants such as `0xffffffff80000000`, `0x7fffffff`, and `0xffffffff`. Important symbols are just the literal constants and `$2/$4`; risk is incorrect canonicalization of 32-bit immediates into 64-bit address forms.
