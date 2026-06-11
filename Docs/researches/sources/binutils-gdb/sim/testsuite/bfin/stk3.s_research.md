# Research: sources/binutils-gdb/sim/testsuite/bfin/stk3.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk3.s`
Another frame-layout regression, but `try` and `bar` both save `(R7:0, P5:0)` and `bar` reads its incoming stacked value via `[FP + 8]`. It depends on correct interaction of `LINK`/`UNLINK`, frame-pointer-relative addressing, and multi-register spill format; study this when debugging nested-frame addressing rather than raw push/pop.
