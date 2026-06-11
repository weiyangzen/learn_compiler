# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_j_mv_pop.S

Source group: `group-000652-e65f43d02c93`
Grouped report: `Docs/researches/groups/group-000652-e65f43d02c93_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_ex1_raise_j_mv_pop.S`
Purpose: same EX1 jump-based sequencing test as `c_seq_ex1_j_mv_pop.S`, but with interrupts inserted before the `JUMP.S` sites. It depends on the full operating-environment harness and integrates as jump-plus-interrupt interaction coverage. Risk/study note: because both `RAISE` and `JUMP.S` redirect control, this file is sensitive to exact stage ordering.
