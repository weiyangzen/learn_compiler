# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_pair_m_s.s`
**Purpose:** `(S2RND)` coverage for MUNOP pair-form multiplies. **Symbols/config:** Uses pair destinations only, but expected values frequently saturate, especially in later mixed-order chains. **Deps/integration:** Completes the pair-form modifier sweep for saturating/rounding behavior. **Risks/study notes:** Strong boundary-value stress test, though saturation can mask exact intermediate arithmetic errors.
