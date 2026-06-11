# Research: sources/binutils-gdb/gas/testsuite/gas/m68hc11/movb.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68hc11/movb.s`
Purpose: dense operand-matrix test for HC12 `movb`/`movw`. Important symbols/config: constants `dog*`/`cat*`, many indexed/indexed, ext/indexed, imm/indexed combinations across `x/y/pc/sp` and signed offsets. Dependencies/integration: validates operand parser combinatorics and exact offset encoding thresholds. Risks/study notes: breadth is the feature; this is a good stress file for ambiguous address syntax.
