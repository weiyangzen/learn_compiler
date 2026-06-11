# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-n64.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-n64.s`
Purpose: n64-oriented test for `ld/sd/lw/sw/dla` using real 64-bit constants and 64-bit base addressing from `$3`. Important symbols are the literal operands and `dla`; risk is wrong decomposition of full-width constants or using 32-bit relocation logic where 64-bit synthesis is required.
