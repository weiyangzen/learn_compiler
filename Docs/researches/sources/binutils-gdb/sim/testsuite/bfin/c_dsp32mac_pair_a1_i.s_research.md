# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1_i.s`
**Purpose:** `(IS)` variant of `pair_a1`, stressing A1-directed MACs under integer-style modifier paths. **Symbols/config:** Uses `A0 = ... (IS)` side effects alongside `Rn = (A1 ...)`, and later includes pure `Rn = (A1 ...) (IS)` forms plus `(M,IS)` cases. **Deps/integration:** Modifier-specific regression within the bfin simulator testsuite. **Risks/study notes:** Good reference for how writeback to `A1` stays stable while the companion `A0` path changes mode.
