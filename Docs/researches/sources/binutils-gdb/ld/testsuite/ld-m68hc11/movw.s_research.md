# Research: sources/binutils-gdb/ld/testsuite/ld-m68hc11/movw.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-m68hc11/movw.s`
Purpose: Regression for misaligned `R_M68HC12_16B` handling with `movw`. Important symbols/config: several `movw` addressing forms using `x`, `y`, and `sp` offsets. Integration/risk/study: the relocation bug depends on operand encoding width/alignment, so the form matrix matters more than control flow.
