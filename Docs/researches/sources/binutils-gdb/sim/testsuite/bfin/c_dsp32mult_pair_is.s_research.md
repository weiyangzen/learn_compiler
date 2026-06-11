# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_is.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_is.s`
**Purpose:** `(ISS2)` variant of pair-form multiply coverage. **Symbols/config:** Same instruction skeleton as the baseline, including the later mixed-order pair chains, but the paired destination side uses `(ISS2)`. **Deps/integration:** Another member of the systematic pair-form mode matrix. **Risks/study notes:** Keeps more baseline-like constants than `_i` in some places, so it is useful for fine-grained semantic comparison.
