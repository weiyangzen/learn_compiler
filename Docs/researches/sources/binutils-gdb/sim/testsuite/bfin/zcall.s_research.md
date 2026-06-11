# Research: sources/binutils-gdb/sim/testsuite/bfin/zcall.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/zcall.s`
Nested-call ABI test: `_foo` sets up arguments and calls `_m2`, which forwards one stacked argument into `_m1`; each function validates register/stack contents via `[FP + 8]`. The file is valuable for verifying that `CALL`, `LINK`, stacked arguments, and transitive frame access all align.
