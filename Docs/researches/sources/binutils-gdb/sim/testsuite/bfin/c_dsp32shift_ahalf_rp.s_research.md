# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rp.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_ahalf_rp.s`
Purpose: Tests non-saturating halfword `ASHIFT` with negative counts on positive data, i.e. arithmetic right shifts that should not sign-fill with ones. Important symbols: `ASHIFT` over half lanes, negative count setup via `.L = -1/-15/-16`, and expected progressive zero-fill for positive values. Dependencies/integration: ISA regression for the simulator’s arithmetic-right implementation on positive operands, complementary to the negative-input file. Risks/study notes: this file is especially useful for separating arithmetic right shift from logical right shift only when sign bits differ; for positive values the two coincide, so the high-value cases matter more.
