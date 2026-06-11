# Research: sources/binutils-gdb/sim/testsuite/bfin/stk4.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk4.s`
Builds on `stk3.s` by adding an extra `foo` call inside `bar`, so the stacked `0x1234` must survive another call boundary while still being visible via `[FP + 8]`. Its integration role is checking deeper call nesting and callee-save behavior, with the main risk being silent corruption of stack slots that simpler stack tests would miss.
