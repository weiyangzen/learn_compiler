# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_tu.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_tu.s`
**Purpose:** Direct-register multiply tests using `(TFU)`. **Symbols/config:** Runs the standard operand matrix plus mixed-order sequences, all under the TFU-tagged form. **Deps/integration:** Verifies one more encoding/semantics branch in the simulator. **Risks/study notes:** The file keeps more non-saturated outputs than `_i/_is`, making it useful for exact arithmetic regressions.
