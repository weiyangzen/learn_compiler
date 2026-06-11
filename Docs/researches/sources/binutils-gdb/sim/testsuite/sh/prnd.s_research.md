# Research: sources/binutils-gdb/sim/testsuite/sh/prnd.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/prnd.s`
Purpose: validates DSP packed rounding `prnd` on several fixed-point-like values and under conditional execution. Important cases are `0xa5a5a5a5 -> 0xa5a60000`, `1 -> 1`, `1.4999999 -> 1`, and `1.5 -> 2`, making the rounding rule visible. Integration role is fixed-point DSP rounding coverage.
