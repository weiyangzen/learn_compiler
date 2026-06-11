# Research: sources/binutils-gdb/sim/testsuite/bfin/simple0.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/simple0.s`
Minimal smoke test: load `R0 = 5`, decrement once, assert low half equals `4`, then `pass`. It depends only on `testutils.inc` and mainly proves basic immediate arithmetic and `DBGA` checking work end to end.
