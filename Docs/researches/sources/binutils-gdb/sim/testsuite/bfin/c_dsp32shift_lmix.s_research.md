# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lmix.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lmix.s`
Purpose: Mixed-scope logical-shift regression across halfword lanes, full registers, accumulators, positive/negative counts, and negative source values. Important symbols: `LSHIFT` on `.H/.L`, scalar `LSHIFT`, vector `LSHIFT ... (V)`, and accumulator `A0 = LSHIFT A0 BY ...`. Dependencies/integration: analogous to `amix`, intended to cross-check consistency between logical shift implementations in multiple execution units. Risks/study notes: this file is a good study bridge between the focused `lhalf_*`/`lf` suites and the underlying instruction family because it places related forms side by side.
