# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_lp_s.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_lp_s.s`
Purpose: Saturating halfword `ASHIFT` test for positive operands and left counts. Important symbols: `(S)` saturation, lane-local source/destination permutations, and expected clipping to `0x7fff`/`0x7fff0000` style results instead of wraparound or sign-bit flips. Dependencies/integration: same BFIN simulator harness, targeted at validating saturating DSP half-shift behavior separately from plain `ASHIFT`. Risks/study notes: several checks are commented or malformed (`ECKREG` typo in a comment), so this file also captures historical uncertainty around exact saturating outputs on boundary widths.
