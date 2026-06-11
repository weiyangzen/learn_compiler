# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_u.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_u.s`
**Purpose:** `(FU)` coverage for MUNOP pair-form multiplies. **Symbols/config:** Same sparse pair topology as `_m`, with later mixed-order cases producing visibly unsigned/fractional-looking result patterns. **Deps/integration:** Standard Blackfin simulator regression. **Risks/study notes:** Helpful when checking that pair-form writeback remains correct under alternate arithmetic mode, since the structural coverage is otherwise stable.
