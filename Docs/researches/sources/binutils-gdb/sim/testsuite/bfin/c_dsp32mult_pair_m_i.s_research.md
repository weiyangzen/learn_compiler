# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_i.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_i.s`
**Purpose:** `(IS)` coverage for MUNOP-style pair multiplies. **Symbols/config:** Reuses the same sparse pair structure as `_m`, but every pair result uses `(IS)` semantics. **Deps/integration:** Mode-specific regression for pair-form partial/mixed usage. **Risks/study notes:** Useful for spotting whether pair-result packing changes only values or also interaction with source overlap.
