# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins.s`
Purpose: immediate-acceptance test using `.equ` symbols on 64-bit LoongArch. Important symbols/config: constants `a`..`e`, then immediate-bearing arithmetic, shifts, system ops, memory ops, and FP loads/stores. Dependencies/integration: validates expression substitution into many operand classes, including CSR, cache, TLB, and address offsets. Risks/study notes: good study file for which instructions accept symbolic expressions instead of literals.
