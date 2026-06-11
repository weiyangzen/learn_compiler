# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_u.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_u.s`
**Purpose:** `(FU)` coverage for MUNOP direct-register multiplies. **Symbols/config:** Keeps the one-lane write structure while changing arithmetic mode, with several later blocks using mixed source ordering to shake out decoder issues. **Deps/integration:** Part of the same variant matrix as `_m_i/_m_s/_m_t`. **Risks/study notes:** Compare against `_m_t` and base `_m` to separate arithmetic-mode bugs from partial-register update bugs.
