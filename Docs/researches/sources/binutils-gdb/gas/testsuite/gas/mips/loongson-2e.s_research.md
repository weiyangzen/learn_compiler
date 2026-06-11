# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2e.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2e.s`
Purpose: opcode acceptance suite for Loongson 2E extensions, covering integer `.g` ops, FPU fused ops, MMI/SIMD ops, fixed-point ops using FPR syntax, and MIPS5 paired-single instructions. Integration role is vendor-ISA coverage under `.set noreorder`; risk is alias collisions with standard MIPS mnemonics or target-feature gating mistakes.
