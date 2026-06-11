# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_brcc_mp_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_brcc_mp_mv_pop.S`
Purpose: EX2 misprediction test using branch forms like `IF CC JUMP ... (BP)` with `CC` cleared so the pipeline must recover while reg moves and push/popmultiple are in flight. Important symbols are the predicted-branch `(BP)` suffix and the same move/stack skeleton; it integrates as branch-recovery coverage rather than plain branch execution. Study note: this is intentionally more brittle than the EX1 branch tests because it depends on mispredict flush timing.
