# Research: sources/binutils-gdb/sim/testsuite/bfin/dsp_d0.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/dsp_d0.s`
Purpose: verify basic 32-bit loads through index registers with post-increment and modifier increments. It first walks `vec` with `[I0++]`, then reloads from the start and uses `[I3 ++ M1]` to show custom stepping through the same data. This is a very small DAG/data-load regression.
