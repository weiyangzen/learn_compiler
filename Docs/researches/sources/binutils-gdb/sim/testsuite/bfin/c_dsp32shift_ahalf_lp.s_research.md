# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_lp.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_lp.s`
Purpose: Tests non-saturating halfword `ASHIFT` on positive data with positive left counts. Important symbols: `ASHIFT` over `.L/.H` combinations, with explicit boundary counts `0`, `1`, `15`, `16`; expected values show when left shifts cross into sign bit or zero out. Dependencies/integration: Blackfin-only assembly test using `testutils.inc`; this is a lane-level regression complementary to negative-data coverage. Risks/study notes: because positive data becomes `0x8000` or `0x0000` at larger counts, the file is useful for distinguishing arithmetic-left semantics from generic logical-left expectations.
