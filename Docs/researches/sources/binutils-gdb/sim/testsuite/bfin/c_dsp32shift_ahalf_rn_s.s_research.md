# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rn_s.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rn_s.s`
Purpose: Saturating-mode companion to `ahalf_rn`; it verifies `ASHIFT ... (S)` for arithmetic right shifts of negative halfword data. Important symbols: same negative-count setup and `.L/.H` permutation matrix, but operations carry `(S)` where supported. Dependencies/integration: mostly mirrors non-saturating right-shift coverage to ensure the simulator does not incorrectly alter already sign-preserving right shifts under saturation mode. Risks/study notes: a few operations omit `(S)` despite the file name, which makes this a mixed-coverage test and a possible source of false assumptions if read as purely saturating.
