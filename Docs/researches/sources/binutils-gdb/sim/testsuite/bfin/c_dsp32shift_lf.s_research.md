# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lf.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_lf.s`
Purpose: Tests full-register `LSHIFT` over mixed data and mixed counts, including positive left counts, negative right counts, and edge values. Important symbols: scalar `LSHIFT`, packed/vector `LSHIFT ... (V)`, and count values up to `16` or down to `-16`. Dependencies/integration: broad coverage for logical shift semantics, distinct from arithmetic-shift files because sign bits are not preserved on right shift. Risks/study notes: several values with high bits set make the difference from `ASHIFT` visible; comments and checks sometimes conflict slightly, so checked outputs should be trusted.
