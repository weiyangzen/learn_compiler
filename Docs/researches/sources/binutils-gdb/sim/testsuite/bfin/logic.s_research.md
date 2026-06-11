# Research: sources/binutils-gdb/sim/testsuite/bfin/logic.s

Source group: `group-000654-f4c68232966d`
Grouped report: `Docs/researches/groups/group-000654-f4c68232966d_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/logic.s`
Small arithmetic/logic sanity test for `&`, `|`, `^`, and unary `~` on loaded data words, using `DBGA` on high/low halves instead of explicit branch checks. It depends only on `testutils.inc` and the local `data0` block, which is laid out as halfwords but consumed as words through `[P0++]`. This is a straightforward ALU regression with low structural risk; the main study point is that expected values are encoded per halfword, so it doubles as an endian/layout check for the simulator’s data loads.
