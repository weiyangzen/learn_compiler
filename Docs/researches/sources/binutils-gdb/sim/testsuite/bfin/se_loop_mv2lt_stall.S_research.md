# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lt_stall.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lt_stall.S`
Purpose: stall-sensitive test for loop-top register updates (`LT0/LT1`) after a load from `P2`. The scenario matrix mirrors the lower-bound test: varying NOP distance between `R5 = [P2++]` and `LTx = ...`, plus a final case restoring `LTx` from the stack after `SSYNC`. Dependencies are the same operating scaffold and fixed memory section; study note is that the file specifically writes `R5` with the load, keeping dataflow busy while testing whether the later `LTx` move commits correctly under stall.
