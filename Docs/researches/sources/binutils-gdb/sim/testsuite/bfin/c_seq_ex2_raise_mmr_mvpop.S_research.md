# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmr_mvpop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmr_mvpop.S`
Purpose: combines interrupt raises with EX2 MMR accesses, reg moves, and popmultiple. Important symbols are `RAISE`, `CSYNC`, and MMR readback through `[ P1 ]`; it integrates as the interrupt-enabled counterpart of `c_seq_ex2_mmr_mvpop.S`. Study note: final `I*` values show handler execution, while `R0` retains the MMR payload.
