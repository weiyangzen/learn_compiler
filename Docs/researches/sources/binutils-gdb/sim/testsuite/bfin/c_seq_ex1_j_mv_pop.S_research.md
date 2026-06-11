# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_j_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_j_mv_pop.S`
Purpose: EX1 short-jump coverage with reg moves and push/popmultiple, using `JUMP.S` to skip blocks that would otherwise mutate stack and register state. It depends on the same OS harness and integrates as the non-call, non-branch-predicate control-flow baseline. Study note: this file is especially good for spotting whether skipped instructions still commit side effects.
