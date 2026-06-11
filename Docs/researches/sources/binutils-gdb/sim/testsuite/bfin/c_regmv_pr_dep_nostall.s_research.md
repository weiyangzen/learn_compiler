# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_nostall.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_dep_nostall.s`
Purpose: checks pointer-register forwarding chains that should not stall, covering `P*` to `R*`, `I*`, `M*`, `L*`, `B*` and back from `I/M/L/B` into pointer registers. It depends on `testutils.inc` and integrates as the no-stall counterpart for pointer-class hazards. Risk/study note: like other dependency tests here, some repeated `imm32 b0` initializations mean later reads may rely on preserved earlier state, so tracing live register contents matters.
