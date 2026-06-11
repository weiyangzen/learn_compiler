# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dep_nostall.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dep_nostall.s`
Purpose: stresses forwarding paths that should not require a stall when moving from `R*` into `R*`, `P*`, `I*`, `M*`, `L*`, `B*`, and system regs like `ASTAT`/`RETS`, then consuming results immediately. Dependencies are `testutils.inc` and visible special registers `I*`, `M*`, `L*`, `B*`, `ASTAT`, `RETS`; integration role is pipeline-hazard coverage for no-stall move classes. Risk/study note: repeated initializers like multiple `imm32 m0` or `imm32 b0` overwrite the same register and imply that some later checks depend on prior block state rather than fresh init, so read this file carefully block by block.
