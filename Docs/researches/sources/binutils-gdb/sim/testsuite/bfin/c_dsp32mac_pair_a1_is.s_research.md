# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_is.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_is.s`
**Purpose:** Exercises `pair_a1` under `(ISS2)`. **Symbols/config:** Similar structure to `_i`, but every companion `A0` form uses `(ISS2)`; several later blocks also test reading back `A1` directly with no new multiply on that side. **Deps/integration:** Same harness and machine binding as sibling files. **Risks/study notes:** Valuable for comparing constant deltas against `_i` when only the execution modifier changes.
