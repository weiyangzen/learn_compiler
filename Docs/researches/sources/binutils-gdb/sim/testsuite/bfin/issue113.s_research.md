# Research: sources/binutils-gdb/sim/testsuite/bfin/issue113.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue113.s`
Purpose: verify `SIGNBITS A0` writes only `R0.L` and preserves `R0.H`. After setting `A0.x = 0x10` and seeding `R0` with `0x0006:0x0038`, the instruction should leave `R0.H = 0x0006` and set `R0.L = 0xfffa`. It is a small special-op regression.
