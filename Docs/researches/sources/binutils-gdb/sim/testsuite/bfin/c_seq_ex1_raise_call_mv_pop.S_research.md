# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_call_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_call_mv_pop.S`
Purpose: combined interrupt and subroutine-call coverage for EX1, layered on top of the move/push/pop scaffold. Important symbols are `RAISE 2/5/6/7/8/9`, `CALL`, and `SUBR1..3`; it integrates as a cross-test for event delivery and call-stack semantics. Study note: compare its final `I0..I3` values with the call-only variant to isolate added interrupt side effects.
