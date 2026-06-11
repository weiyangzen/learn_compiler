# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_u.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_u.s`
**Purpose:** `(FU)` variant of A1-centered paired MAC operations. **Symbols/config:** Uses `Rn = (A1 ...)` with `A0 ... (FU)` companions and later `(M,FU)` forms. **Deps/integration:** Another row in the simulator’s modifier cross-product for `dsp32mac`. **Risks/study notes:** Compare against base `pair_a1` and `_s` to see how the modifier affects both accumulator snapshots and packed register outputs.
