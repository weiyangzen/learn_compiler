# Research: sources/binutils-gdb/sim/testsuite/bfin/fact.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/fact.s`
This file implements recursive factorial in assembly and validates results from 1! through 13!. `_fact` uses `LINK 0`, saves `R7`, performs the recursive call for `n >= 2`, multiplies on unwind, and restores state with `UNLINK`/`RTS`. Integration role: stack frame, call/return, recursion, and arithmetic truncation coverage in one compact example.
