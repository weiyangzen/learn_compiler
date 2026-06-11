# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_overflow.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/imm_overflow.s`
Purpose: branch-immediate overflow test. Important symbols/config: `.fill 0x3ffffff, 4, 0` then `b .L1`. Dependencies/integration: forces a backward branch distance beyond encoding range. Risks/study notes: only the layout distance matters.
