# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_rn.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lhalf_rn.s`
Purpose: Halfword `LSHIFT` with negative counts, i.e. logical right shift, applied to negative-valued halfword data. Important symbols: negative count immediates in `.L`, `LSHIFT` over low/high halves, and expected zero-fill rather than sign-fill. Dependencies/integration: critical distinction point from `ASHIFT` right-shift files, because negative operands expose logical-vs-arithmetic behavior clearly. Risks/study notes: upper-half cases with `0x800x` patterns are especially useful for catching accidental arithmetic-right implementation.
