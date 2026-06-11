# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-b16.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-b16.s`
Purpose: long-distance branch-size test for microMIPS compact branches, with `.space 65536` forcing large separation before `b16`, `bnez16`, `beqz16`, and unsuffixed forms. Integration role is branch-range validation across 16-bit and generic spellings; risk is wrong relaxation or incorrect overflow handling.
