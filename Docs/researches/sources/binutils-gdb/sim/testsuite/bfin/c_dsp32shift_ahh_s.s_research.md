# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahh_s.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahh_s.s`
Purpose: Saturating packed-half `ASHIFT ... (V, S)` test. Important symbols: `ASHIFT` with both vector and saturation flags, plus boundary counts and both left/right cases. Dependencies/integration: this is the packed-register analogue of `ahalf_*_s` tests, verifying that saturation is applied independently to each 16-bit lane in vector mode. Risks/study notes: expected values clamp heavily to `0x7fff`/`0x8000` lane patterns, so this file is the clearest reference here for per-lane saturation semantics.
