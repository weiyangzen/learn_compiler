# Research: sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-out.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/hwloop-branch-out.s`
Purpose: validate leaving a hardware loop early via `JUMP` or `CALL` from the start, middle, or end of the loop body. The test macros encode expected counts for `R5`/`R6`/`R7` and the final `LC0`, distinguishing plain exits from call-outs that return later through `__ret`. It integrates as complementary coverage to `hwloop-branch-in.s`.
