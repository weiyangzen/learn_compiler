# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dr.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_dr_dr.s`
Purpose: exhaustive plain data-register move coverage, broadcasting each source `R0..R7` into all data-register destinations. Important symbols are just the move chains and `CHECKREG`; it depends on `testutils.inc` and integrates as the simplest DR-to-DR semantic baseline. Study note: because every block is a full-source fanout, it is easy to compare simulator behavior against a single expected source value.
