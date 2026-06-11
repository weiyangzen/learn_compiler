# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_rot_mix.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_rot_mix.s`
Purpose: Mixed-data rotate regression, similar to `rot` but with more varied sign/high-bit patterns and an explicit accumulator case. Important symbols: `ROT` on registers and `A0`, with counts spanning small positives, large positives, and negatives. Dependencies/integration: complements `rot` by stressing data-dependent edge cases rather than just count-dependent ones. Risks/study notes: because many checks reuse known-good patterns from `rot`, divergences here are likely tied to sign/high-bit handling rather than core rotate normalization.
