# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp64-pic.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-gp64-fp64-pic.s`
Purpose: full 64-bit GPR/FPR PIC macro-expansion test, including 64-bit `li.d` to both GPR and FPR destinations plus 64-bit compare/address pseudos. Important difference from `gp64-fp32-pic` is true 64-bit FPR constant load via `dmtc1`/`ldc1`; risk is combined GP64/FP64 state affecting both relocations and register transfer sequences.
