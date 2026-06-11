# Research: sources/binutils-gdb/sim/testsuite/bfin/abs-2.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/abs-2.S`
Purpose: Precise `ABS` instruction flag test on a negative non-overflow input. Key items: `test.h` symbolic masks, saved `ASTAT` before/after, and checks for cleared, set, and unaffected flags. Integration role: narrow status-register oracle for ABS. Risks/study notes: highly useful for flag regressions because it distinguishes unchanged bits from cleared/set bits.
