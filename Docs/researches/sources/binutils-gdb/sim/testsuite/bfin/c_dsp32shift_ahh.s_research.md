# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahh.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahh.s`
Purpose: Tests vector-style full-register `ASHIFT ... (V)` where each 16-bit half of a 32-bit register is shifted independently. Important symbols: `ASHIFT Rn BY Rm.L (V)`, chained transformations, and counts spanning `0`, small positives, `15`, `16`, and negatives; expected results show per-half arithmetic behavior rather than scalar 32-bit shifts. Dependencies/integration: important for validating the DSP vector/packed execution path, not just scalar or half-lane writeback forms. Risks/study notes: chained reuse of prior results means failures can cascade; the file is best read as multiple scenario blocks rather than a single linear proof.
