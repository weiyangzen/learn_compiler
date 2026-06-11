# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_is.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0_is.s`
**Purpose:** Tests the same `pair_a1a0` family with `(ISS2)`. **Symbols/config:** Every dual-output operation couples an `A1` destination with an `(ISS2)` `A0` side; later blocks include `(M)` on `A1` while preserving `(ISS2)` on `A0`. **Deps/integration:** Fits the simulator’s matrix of modifier-specific MAC regressions. **Risks/study notes:** Some expected values hit architectural extrema, so this is useful when validating saturation-like corner behavior in dual-output forms.
