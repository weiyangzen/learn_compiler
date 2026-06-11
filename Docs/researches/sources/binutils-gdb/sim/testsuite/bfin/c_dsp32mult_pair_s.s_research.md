# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_s.s`
**Purpose:** Pair-form multiply coverage with `(S2RND)`. **Symbols/config:** Mirrors the baseline `pair.s` structure, but many outputs saturate to extreme values during the chained pair operations. **Deps/integration:** Blackfin simulator regression for saturating pair results. **Risks/study notes:** High-value file for corner behavior, especially because pair-write chaining amplifies small arithmetic differences.
