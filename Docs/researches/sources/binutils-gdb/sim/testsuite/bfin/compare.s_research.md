# Research: sources/binutils-gdb/sim/testsuite/bfin/compare.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/compare.s`
This is the minimal compare-and-branch smoke test: `R0 == R1` sets `CC`, and two `IF !CC JUMP` instructions, one with `(bp)`, must both fall through to `pass`. Its purpose is basic compare correctness plus predicted-branch syntax coverage.
