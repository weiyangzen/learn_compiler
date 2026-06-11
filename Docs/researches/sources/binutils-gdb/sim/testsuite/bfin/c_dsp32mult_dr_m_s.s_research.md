# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_s.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_m_s.s`
**Purpose:** `(S2RND)` variant of the partial-destination direct-register multiply tests. **Symbols/config:** Only one halfword is updated per instruction, but results now reflect rounding/saturation-sensitive behavior. **Deps/integration:** Complements `_m`, `_m_i`, `_m_t`, and `_m_u` by holding instruction shape constant while changing the execution modifier. **Risks/study notes:** Partial writes plus saturation can hide errors if only one lane is examined; this file’s preserved halves help catch that.
