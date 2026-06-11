# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dr.s`
Purpose: exhaustive pointer-register to data-register move coverage for `P1..P5`, `SP`, and `FP`. Important symbols are the repeated `R0..R7 = Px` broadcasts and `CHECKREG`; it depends on `testutils.inc` and integrates as the pointer-to-data baseline. Study note: `P0` is commented out, so the tested pointer domain is intentionally partial.
