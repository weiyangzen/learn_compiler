# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_brcc_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_brcc_mv_pop.S`
Purpose: combines `RAISE` with EX1 conditional branches, reg moves, and grouped popmultiple. Important symbols are the same `IF !CC JUMP`/`IF CC JUMP` structure plus interrupt handlers mutating `I*`; it integrates as branch-plus-interrupt ordering coverage. Risk/study note: this is one of the denser control-path tests, so failures can come from either branch flush behavior or interrupt timing.
