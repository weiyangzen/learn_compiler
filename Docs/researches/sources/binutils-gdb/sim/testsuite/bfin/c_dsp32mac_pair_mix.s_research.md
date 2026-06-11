# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_mix.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_mix.s`
**Purpose:** Mixed-form companion to the MAC pair tests, covering register-pair destinations, accumulator-only writes, accumulator-plus-register-pair forms, and `(S2RND)` interactions. **Symbols/config:** Explicitly uses `ASTAT = R0`, `A0 = 0`, then exercises `Rn = (A1 = ...), A0 = ...` patterns and later accumulator accumulation vs replacement. **Deps/integration:** Serves as a broad semantic sampler rather than a single-variant regression. **Risks/study notes:** Useful orientation file for pair-form syntax; however, it spans many behaviors, so failures give less immediate locality than narrower tests.
