# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_is.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a0_is.s`
**Purpose:** Covers the `pair_a0` instruction family under the `(ISS2)` modifier. **Symbols/config:** Mirrors the base scenarios but rewrites the `A0` destination side as `(ISS2)`; later cases mix `(M)` and plain `Rn = (A0 ...) (ISS2)` forms. **Deps/integration:** Part of the Blackfin simulator opcode matrix; depends on `testutils.inc`. **Risks/study notes:** Best read side-by-side with `_i` and `_s` to see which expected values change only because of the execution modifier.
