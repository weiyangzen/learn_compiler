# Research: sources/binutils-gdb/sim/testsuite/sh/pshai.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pshai.s`
Purpose: exhaustive immediate arithmetic shift test `psha #imm, a0` for positive and negative shift counts. Important symbols are the monotonic left shifts from `1` up to bit 31, then reverse shifts back, with comments noting uncertainty around shift-by-32 behavior. Risk: edge semantics for count `32` are explicitly unclear even in the test.
