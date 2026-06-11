# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_imlb.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_imlb.s`
Purpose: broad intra-family move coverage among `I`, `M`, `L`, and `B` registers, including self-moves, rotations, and cross-class copies. Important symbols are the dense reassignment sequences like `I0 = I1`, `M0 = I1`, `L0 = B1`, `B0 = L2`; it depends on `testutils.inc` and integrates as the main non-data-register move matrix test. Risk/study note: many blocks overwrite sources mid-sequence, so this file is especially sensitive to source-read timing and is useful for spotting read-after-write ordering bugs.
