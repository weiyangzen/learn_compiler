# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_iutsh.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_iutsh.s`
**Purpose:** Stress test for mixed direct-register multiply modifiers in one file. **Symbols/config:** Deliberately interleaves `(TFU)`, `(IU)`, `(ISS2)`, `(IH)` and plain forms across halfword-only writes, making this the densest modifier-combination file in the set. **Deps/integration:** Acts as a broad decoder/semantics integration test, not just arithmetic validation. **Risks/study notes:** Hardest file to debug locally, but high value when validating assembler encoding tables and simulator dispatch logic.
