# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lb_stall.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lb_stall.S`
Purpose: stall-sensitive test for moving values into `LB0/LB1` while a prior load from `P2` is in flight. Each loop family (`L0`–`L5`, `M0`–`M5`) varies the distance between `R0 = [P2++]` and the later `LBx = ...`, including a stack-restored bound in the last case, to cover different stall depths. Dependencies are the standard supervisor environment and a populated memory section at `0x00f00100`; study note is that this file isolates lower-bound updates, complementary to the `mv2lc` and `mv2lt` stall tests.
