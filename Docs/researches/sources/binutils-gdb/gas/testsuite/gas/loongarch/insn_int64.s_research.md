# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_int64.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_int64.s`
Purpose: LA64 integer/system/memory superset coverage. Important symbols/config: adds 64-bit immediates, 64-bit memory ops, atomics, GT/LE memory forms, LL/SC acquire-release variants, and richer jump aliases. Dependencies/integration: likely the main integer parser/encoder coverage file for LA64 GAS. Risks/study notes: the atomic families dominate the edge cases, especially operand order and optional trailing zero immediates.
