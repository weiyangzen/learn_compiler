# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp32-fp64.s`
Purpose: non-PIC `gp32/fp64` counterpart to the prior file. Important study point is that `li.d $f0` becomes GP-relative `ldc1` in the non-PIC layout; risk remains FP register-width-dependent pseudo behavior.
