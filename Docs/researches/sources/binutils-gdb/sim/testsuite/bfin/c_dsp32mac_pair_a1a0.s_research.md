# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_pair_a1a0.s`
**Purpose:** Verifies fully paired dual-accumulator MAC instructions that write both `A1` and `A0` results into GPRs on each issue. **Symbols/config:** Patterns like `R7 = (A1 ...), R6 = (A0 ...)`; snapshots use `P1`-`P5`, `SP`, and `FP` to record `A1.w` and `A0.w`. **Deps/integration:** Important integration test for dual-writeback forms in the Blackfin simulator. **Risks/study notes:** High-value file for decode/writeback correctness, but dense state chains make pinpointing the first wrong result harder.
