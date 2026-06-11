# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_acc_acc.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_acc_acc.s`
Purpose: broader data-register to accumulator and accumulator back-to-register coverage, including full `A0 = Rn`, `A?.w = Rn`, `A?.x = Rn`, and cross-copying between accumulators. Important symbols are `A0`, `A1`, `.w`, `.x`, and the checks that distinguish low-word payload from sign/extension state; it depends on `testutils.inc` and integrates as the main DR/ACC move semantics test. Study note: the later blocks intentionally chain accumulator subfield writes, so order matters more here than in the simpler `acc_acc` test.
