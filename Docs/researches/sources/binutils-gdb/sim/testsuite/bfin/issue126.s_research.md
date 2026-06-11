# Research: sources/binutils-gdb/sim/testsuite/bfin/issue126.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue126.s`
Purpose: ensure pointer-register arithmetic with shifts does not accidentally modify `ASTAT`. After initializing registers to zero, it computes `P1 = ( P1 + P0 ) << 2` and `P2 = ( P2 + P0 ) << 1`, then checks `ASTAT` stayed zero. This is a narrow side-effect regression.
