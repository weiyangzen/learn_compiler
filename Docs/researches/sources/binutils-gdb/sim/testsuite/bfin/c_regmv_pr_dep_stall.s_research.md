# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_stall.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_stall.s`
Purpose: stall-sensitive version of pointer-register dependency coverage, with immediate consumption of `P*` results in `R`, `I/M`, and `L/B` destinations. Important configuration is `INIT_M_REGS 0`, which makes untouched `M3` state visible in checks; it depends on `testutils.inc` and integrates as scoreboard/interlock validation for the pointer register file. Study note: final expectations often reflect both move semantics and preserved zero state, so not every checked value comes from the current block’s source immediates.
