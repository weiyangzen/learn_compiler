# Research: sources/binutils-gdb/sim/testsuite/bfin/cmpdreg.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cmpdreg.S`
Purpose: verify `cc = r1 == r0` on full data registers and the exact ASTAT bits it sets. It covers equality for `0x80000000`, equality for `0x7fffffff`, and inequality between signed extremes, expecting `_AC0|_AC0_COPY|_CC|_AZ` for equal cases and `_UNSET` for the mismatch. This is a narrow data-register compare/flag regression.
