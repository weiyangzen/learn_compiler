# Research: sources/binutils-gdb/sim/testsuite/bfin/issue125.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue125.s`
This is a sticky-flag regression for accumulator overflow. The first `A0 += A1` should set `AV0` and `AV0S`; the second `A0 += A1` where `A1 = 0` should clear the live overflow bit while leaving the sticky bit set. Integration role: correctness of transient vs sticky accumulator overflow flags.
