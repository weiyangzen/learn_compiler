# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_call_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_call_mv_pop.S`
Purpose: EX1-stage control-flow test using `CALL`/`RTS` around reg moves and grouped stack ops. Important symbols are `SUBR1`, `SUBR2`, `SUBR3`, which increment `I0..I2`, plus the same push/popmultiple skeleton as other sequencer tests; it integrates as call/return hazard coverage. Study note: final `I*` values are the easiest way to verify that only the intended subroutine bodies executed.
