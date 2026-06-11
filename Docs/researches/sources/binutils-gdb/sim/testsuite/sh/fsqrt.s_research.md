# Research: sources/binutils-gdb/sim/testsuite/sh/fsqrt.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fsqrt.s`
Purpose: checks square root in single and double precision for `0`, `1`, and `4`. Important structure uses repeated doubling to construct `4.0` and integer-valued assertions after `fsqrt`. Risk: negative inputs and non-perfect squares are not covered.
