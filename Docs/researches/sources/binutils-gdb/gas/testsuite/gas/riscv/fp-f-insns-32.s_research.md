# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-32.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/fp-f-insns-32.s`
Purpose: dense positive coverage for RV32 single-precision FP instructions plus FP CSR access pseudos. Important symbols/config include `F`, varied rounding-mode spellings, memory/addressing permutations, and CSR ops like `frcsr`, `fscsr`, `fsrm`. Dependencies are F-extension parser tables, CSR alias handling, and load/store offset validators; risk is broad because this mixes arithmetic, moves, conversions, and CSR pseudos in one file.
