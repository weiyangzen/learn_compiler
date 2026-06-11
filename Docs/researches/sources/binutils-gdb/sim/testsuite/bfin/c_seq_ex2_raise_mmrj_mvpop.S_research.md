# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmrj_mvpop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex2_raise_mmrj_mvpop.S`
Purpose: the densest EX2 variant here, mixing `RAISE`, `CSYNC`, MMR access, `JUMP.S`, reg moves, and grouped stack traffic. It depends on the same boot/vector harness and integrates as a combined timing test for redirect, fence, and interrupt behavior. Risk/study note: any stage-order bug can surface here, so it is best used after simpler MMR and jump variants already pass.
