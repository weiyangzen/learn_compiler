# Research: sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_stall.s

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_regmv_imlb_dep_stall.s`
Purpose: complementary stall-sensitive coverage for moves between `R*` and `I/M/L/B` classes where immediate reuse can require pipeline interlocks. It depends on `testutils.inc`, uses the same register families as the no-stall file, and integrates as latency/scoreboard validation rather than just move correctness. Study note: compare this file directly with `c_regmv_imlb_dep_nostall.s`; the expected values show which paths are meant to survive immediate consumption even under tighter hazards.
