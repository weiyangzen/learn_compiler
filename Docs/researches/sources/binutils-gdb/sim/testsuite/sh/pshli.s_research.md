# Research: sources/binutils-gdb/sim/testsuite/sh/pshli.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/pshli.s`
Purpose: immediate logical shift test `pshl #imm, a0`. Important coverage shows zero-fill behavior from `0x10000` up through overflow to zero at shift `16`, then reverse shifts back. Study note: compare with `pshai.s` to separate arithmetic and logical right-shift semantics.
