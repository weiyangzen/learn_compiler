# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_s.s`
**Purpose:** `(S2RND)` coverage for the dual-accumulator `pair_a1a0` family. **Symbols/config:** Uses identical instruction shapes to the base file but the `A0` side is `(S2RND)`; later blocks preload `A0`/`A1` from GPRs before issuing MACs, broadening state coverage. **Deps/integration:** Shared simulator harness and accumulator model. **Risks/study notes:** Strong saturation/rounding stress file; several blocks intentionally force zero/extreme results after preloading accumulators.
