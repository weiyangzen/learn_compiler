# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_t.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_t.s`
**Purpose:** Tests partial-destination direct-register multiplies with `(T)`. **Symbols/config:** Same MUNOP structure as `_m`, but expected values show truncation/rounding-path differences in the updated halfword only. **Deps/integration:** Simulator regression for another result-mode variant. **Risks/study notes:** Useful after baseline `_m` because the unchanged halfword provides a built-in control for write-mask correctness.
