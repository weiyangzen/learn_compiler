# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lc_stall.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lc_stall.S`
This is the stall-oriented counterpart to `se_loop_mv2lc.S`: `IGV15_ISR` first seeds the stack with two `P0` values, then for both loop banks writes `LCx` after a load from `P2`, with increasing NOP spacing and one stack-sourced `LCx = [sp++]` case. Integration role is to verify that count-register writes are not lost or misordered when the pipe is load-stalled. Study note: unlike the non-stall version, the interesting variable is latency between load and `LCx` assignment, not mid-loop count replacement.
