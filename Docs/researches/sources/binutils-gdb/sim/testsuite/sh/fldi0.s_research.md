# Research: sources/binutils-gdb/sim/testsuite/sh/fldi0.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fldi0.s`
Purpose: verifies `fldi0` only affects targeted single-precision registers. Important structure alternates even registers loaded with zero while odd registers remain at the `0xa5a5a5a5` pattern from the harness. Integration role is simple decode/write-mask correctness.
