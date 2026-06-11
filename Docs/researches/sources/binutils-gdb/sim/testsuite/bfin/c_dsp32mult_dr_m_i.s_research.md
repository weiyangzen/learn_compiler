# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_i.s`
**Purpose:** `(IS)` coverage for the MUNOP/partial-destination direct-register multiplies. **Symbols/config:** Mixes high-half and low-half writes under `(IS)` using both source overlap and preserved halves. **Deps/integration:** Extends the partial-write coverage of `c_dsp32mult_dr_m.s` into a modifier-sensitive path. **Risks/study notes:** Because only one lane changes per instruction, this file is useful for spotting write-mask bugs separately from arithmetic bugs.
