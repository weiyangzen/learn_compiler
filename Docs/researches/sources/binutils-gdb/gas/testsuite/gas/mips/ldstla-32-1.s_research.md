# Research: sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/ldstla-32-1.s`
Purpose: stress 32-bit-mode handling of `ld/sd/lw/sw/la` with 64-bit-looking constants that are outside simple sign-extended 32-bit cases. Important configuration is plain `.text` with both register-indirect and absolute operand spellings; risk is silent truncation, wrong macro decomposition, or inconsistent acceptance across load/store/address pseudos.
