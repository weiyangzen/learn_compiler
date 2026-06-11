# Research: sources/binutils-gdb/sim/testsuite/bfin/issue175.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue175.s`
Purpose: verify packed saturating add/sub with `ASL` on extreme halfword values and then on zeros. The first block checks both results saturate to `0x80007fff` and that `ASTAT` contains the expected low/high parts; the second block proves the zero case yields only the zero flag. Integration role: packed-lane saturation plus flag aggregation.
