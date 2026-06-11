# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_mmrj_mvpop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_mmrj_mvpop.S`
Purpose: extends the previous MMR test with `JUMP.S` control-flow skips. Important symbols are the MMR address `0xFFE02034`, jump labels, and grouped stack traffic; integration role is checking that MMR side effects survive short control transfers. Risk/study note: this isolates jump interaction without also adding interrupts.
