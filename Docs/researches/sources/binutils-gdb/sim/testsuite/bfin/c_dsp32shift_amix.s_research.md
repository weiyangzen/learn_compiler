# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_amix.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_amix.s`
Purpose: Mixed-scope arithmetic-shift regression covering halfword, full-register, accumulator, left and right counts, positive and negative data, and saturating/non-saturating variants. Important symbols: `ASHIFT` on `.H/.L`, full-register `ASHIFT ... (V)`, accumulator `A0 = ASHIFT A0 BY ...`, and selective `(S)` usage. Dependencies/integration: acts as a cross-check that scalar, packed, and accumulator shift engines agree where they should. Risks/study notes: comments occasionally disagree with the checked value or use “like LSHIFT”, so the checked outputs are more authoritative than the prose.
