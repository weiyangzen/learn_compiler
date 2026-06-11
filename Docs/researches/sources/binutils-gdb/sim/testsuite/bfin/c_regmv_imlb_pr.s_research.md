# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_pr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_pr.s`
Purpose: tests moves from `I*`, `M*`, `L*`, and `B*` into pointer registers `P1..P5`, `SP`, and `FP`. Important symbols are the repeated source fanouts and the extra `R0` assignments used as a sanity check; it depends on `testutils.inc` and integrates as IM/LB-to-pointer coverage. Study note: the comment says “imlb to dr,” but the actual body is pointer-focused.
