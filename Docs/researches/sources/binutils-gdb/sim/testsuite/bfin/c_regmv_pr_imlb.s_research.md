# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_imlb.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_pr_imlb.s`
Purpose: validates pointer-register moves into `I*`, `M*`, `L*`, and `B*`, then reads them back through `R*`. It depends on `testutils.inc`, uses repeated source fanout blocks for each pointer source, and integrates as PR-to-IM/LB coverage. Study note: this is structurally parallel to `c_regmv_dr_imlb.s`, which makes it a good side-by-side comparison for whether pointer sources behave identically to data sources on these destination classes.
