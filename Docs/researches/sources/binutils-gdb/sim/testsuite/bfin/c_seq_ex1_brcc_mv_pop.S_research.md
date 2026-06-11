# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_brcc_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_brcc_mv_pop.S`
Purpose: EX1-stage test for conditional branch resolution interacting with reg moves and push/popmultiple. Important configuration is `ASTAT = 0`, then `IF !CC JUMP` / `IF CC JUMP` forms around move and pop code; it depends on the operating-environment harness but the core integration role is branch-pipeline correctness rather than interrupts. Risk/study note: comments explicitly note that `CHECKREG` cannot be skipped, so the layout of assertions is part of the test design.
