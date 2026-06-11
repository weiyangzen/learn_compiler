# Research: sources/binutils-gdb/sim/testsuite/sh/bxor.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/bxor.s`
Purpose: checks `bxor.b` bit toggling on memory along with T-flag behavior. Important symbols are `_x` and the alternating expected branch outcomes after each toggle. Risk: it does not validate the final memory image directly, only the per-step T results and preserved registers.
