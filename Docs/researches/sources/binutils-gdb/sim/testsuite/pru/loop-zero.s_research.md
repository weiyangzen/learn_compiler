# Research: sources/binutils-gdb/sim/testsuite/pru/loop-zero.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/loop-zero.s`
Purpose: verifies that `loop` with register count `0` executes zero iterations. Important symbols are `r25` as the zero trip count and `r27`/`r28` as untouched-body proofs. Integration role is an edge-case guard against off-by-one loop hardware/simulator implementations.
