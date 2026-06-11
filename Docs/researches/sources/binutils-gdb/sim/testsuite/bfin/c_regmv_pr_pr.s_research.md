# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_pr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_pr.s`
Purpose: tests pointer-register to pointer-register moves among `P1`, `P2`, `P4`, `P5`, and `FP`, including self-moves. Important symbols are the repeated reinitialization blocks before each source fanout; it depends on `testutils.inc` and integrates as the simplest pointer move baseline. Study note: the repeated full reinit makes each block independent, so this file is cleaner than the hazard-oriented pointer tests.
