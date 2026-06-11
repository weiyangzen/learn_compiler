# Research: sources/binutils-gdb/sim/testsuite/sh/fipr.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/fipr.s`
Purpose: exercises SH vector inner-product `fipr` and special-value propagation. Important symbols are vector registers `fv0`/`fv8`, expected accumulation into `fr11`, and hand-crafted `inf`/`qnan`/`snan` constants in data. Risks: comments note unimplemented/disabled negative-NaN handling, so this test is partly documentation of simulator incompleteness.
