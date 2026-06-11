# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_raisecs_lsmmrj_mvp.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_raisecs_lsmmrj_mvp.S`
Purpose: writeback-stage variant of the previous file with interrupts added, combining `RAISE`, `CSYNC`, loads, MMR, jumps, reg moves, and grouped push/pop. Important configuration is unchanged OS boot/vector setup plus the dense sequence of barriers and event injections; it integrates as one of the strongest end-to-end timing tests in this subset. Study note: the final `I0..I3` pattern is the quickest summary of which raised handlers executed on top of the already fenced WB-path traffic.
