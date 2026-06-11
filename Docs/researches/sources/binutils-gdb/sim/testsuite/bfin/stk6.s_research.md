# Research: sources/binutils-gdb/sim/testsuite/bfin/stk6.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/stk6.s`
Synthetic pop test: writes ascending integers into a fake stack area, restores `(R7:0, P5:0)` in one multi-register load, checks register contents 1..14, then round-trips the same register block through stack again. It depends on precise ordering of tuple load/store for both data and pointer registers, making it a good oracle for simulator register-pack encoding.
