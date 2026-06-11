# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_u.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_u.s`
**Purpose:** Tests dual-accumulator `pair_a1a0` operations under `(FU)`. **Symbols/config:** Uses the same `Rn = (A1 ...), Rm = (A0 ...) (FU)` structure, with later `(M)` combinations and plain `A1` pass-through reads. **Deps/integration:** Part of the bfin simulator’s mode-variant matrix. **Risks/study notes:** Good for checking that unsigned/fractional modifier handling remains correct even when both accumulators commit results in the same instruction.
