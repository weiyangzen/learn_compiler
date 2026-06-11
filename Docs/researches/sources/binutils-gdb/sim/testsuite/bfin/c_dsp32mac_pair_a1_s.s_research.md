# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_s.s`
**Purpose:** Tests A1-directed paired MAC instructions with `(S2RND)`. **Symbols/config:** Every block routes A1 results into GPRs while `A0` companion operations use `(S2RND)`; expected values show heavy saturation to `0x7FFFFFFF`/`0x80000000`. **Deps/integration:** Shared Blackfin simulator harness. **Risks/study notes:** Good stress case for edge behavior; several blocks intentionally drive saturation, so this file is useful when debugging accumulator narrowing rules.
