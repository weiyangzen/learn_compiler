# Research: sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lc.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_loop_mv2lc.S`
Purpose: test direct writes to loop counters `LC0/LC1` around existing loops and `LSETUP`, including control-flow interference (`JUMP.S`) and reprogramming counts mid-stream. Important symbols are the `L0`/`L1` early cases using manual `LT/LB` with multiple `LCx = ...` writes, then `L2`–`O9` cases that combine `LSETUP` with later `LCx = P1` or `LCx = P0 >> 1`. Dependencies are minimal standard scaffolding; study risk is that loop semantics depend on precise instruction timing, so these scenarios are brittle to misunderstanding if read without a pipeline model.
