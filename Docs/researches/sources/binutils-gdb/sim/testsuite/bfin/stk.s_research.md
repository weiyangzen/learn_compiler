# Research: sources/binutils-gdb/sim/testsuite/bfin/stk.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk.s`
Stack save/restore regression: initializes GPRs and pointers, saves `(R7:0, P5:0)` to stack, clears registers, restores them, and validates selected values plus `SP`/`FP` recovery against label `a`. It depends on `loadsym`, tuple push/pop syntax, and local data layout; the study note is that it intentionally exercises packed multi-register stack ABI behavior rather than generic arithmetic.
