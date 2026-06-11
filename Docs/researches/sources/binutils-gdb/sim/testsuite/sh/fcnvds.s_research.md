# Research: sources/binutils-gdb/sim/testsuite/sh/fcnvds.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fcnvds.s`
Purpose: verifies double-to-single conversion via `fcnvds dr0, fpul`. Important symbols are `x: .double 5.0`, pointer `ax`, and `fr2` as the converted single-precision landing point. Risk: only one exact integer-valued double is used, so rounding edge cases are untested.
