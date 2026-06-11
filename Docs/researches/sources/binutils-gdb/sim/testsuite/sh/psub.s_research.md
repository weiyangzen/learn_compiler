# Research: sources/binutils-gdb/sim/testsuite/sh/psub.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/psub.s`
Purpose: tests DSP packed subtraction, conditional execution, and pairing with `pmuls`. Important cases are identical operands yielding zero, `100-25=75`, and `25-100=-75`, with combined issue proving `psub` and `pmuls` can coexist. Risk: packed-lane details are abstracted away into scalar-looking results.
