# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/pcaddi.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/pcaddi.s`
Purpose: relocation and expression test for `pcaddi` with local labels. Important symbols/config: `.L1`, `.L2`, and `pcaddi $r12, .L1/.L2`. Dependencies/integration: checks `R_LARCH_PCREL20_S2`-style handling for near labels. Risks/study notes: tiny but useful for direct PC-relative constant materialization.
