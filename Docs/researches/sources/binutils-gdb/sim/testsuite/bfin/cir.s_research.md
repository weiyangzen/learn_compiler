# Research: sources/binutils-gdb/sim/testsuite/bfin/cir.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/cir.s`
This is a small circular-addressing edge test. It sets `B0 = 0`, `I0 = 0x1100`, `L0 = 0x10c0`, `M0 = 0`, then performs `I0 += M0` and expects `I0` normalized to `0x40`. The study value is the modulo-address normalization rule when the current index is already outside the circular window.
