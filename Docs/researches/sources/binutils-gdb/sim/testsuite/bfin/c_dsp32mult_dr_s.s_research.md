# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_s.s`
**Purpose:** Direct-register multiply coverage with `(S2RND)`. **Symbols/config:** Reuses the baseline operand grid but expected values show saturating/rounded outcomes; mix-order blocks remain to test overlap behavior under the new mode. **Deps/integration:** Standard Blackfin simulator regression. **Risks/study notes:** Strong at boundary testing because many results move toward architectural limits.
