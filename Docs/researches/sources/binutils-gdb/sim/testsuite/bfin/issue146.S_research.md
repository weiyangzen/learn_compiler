# Research: sources/binutils-gdb/sim/testsuite/bfin/issue146.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/issue146.S`
This is an accumulator add/sub saturation/flag regression. With seeded `A0`/`A1`, the parallel `R3 = A1 + A0, R7 = A1 - A0 (S)` must produce an `ASTAT` image of `(_VS|_V|_V_COPY|_AN)`. Integration role: combined accumulator arithmetic and flag update correctness.
