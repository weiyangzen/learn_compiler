# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins_32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_ins_32.s`
Purpose: 32-bit subset version of immediate-expression coverage. Important symbols/config: reduced `.equ` set and omission of 64-bit-only instructions. Dependencies/integration: ensures GAS gates operand acceptance by ABI/ISA width. Risks/study notes: compare with `imm_ins.s` to see exactly which forms are LA64-only.
