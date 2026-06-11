# Research: sources/binutils-gdb/sim/testsuite/sh/bclr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bclr.s`
Purpose: validates `bclr.b` on memory and `bclr` on registers by clearing every bit position in sequence. Important symbols are `_x` initialized to all ones and repeated `assertmem`/`assertreg` checkpoints. Risk: extremely deterministic but repetitive; failures usually pinpoint an exact bit position or addressing mode.
