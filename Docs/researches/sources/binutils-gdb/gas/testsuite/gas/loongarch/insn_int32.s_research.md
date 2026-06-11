# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_int32.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/insn_int32.s`
Purpose: consolidated LA32 integer/system/load-store/jump coverage. Important symbols/config: immediate ops, fixed ops, memory ops, barriers, LL/SC forms, `sc.q`, relaxable branches, and a local loop label `.L1`. Dependencies/integration: acts as a broad encode-acceptance smoke test for 32-bit mode. Risks/study notes: it intentionally mixes legal boundaries and alias-like forms; it is closer to a parser matrix than executable logic.
