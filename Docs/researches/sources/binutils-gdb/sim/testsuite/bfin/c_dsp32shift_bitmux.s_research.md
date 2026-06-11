# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_bitmux.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_bitmux.s`
Purpose: Extensive regression for `BITMUX` in both arithmetic-shift-right (`ASR`) and arithmetic-shift-left (`ASL`) modes, including accumulator side effects. Important symbols: `BITMUX( Ra , Rb, A0) (ASR/ASL)`, `A0.w`, and `A0.x`; repeated sequences validate both register-result mutation and accumulator bookkeeping. Dependencies/integration: this covers a more complex DSP data-path instruction than plain shifts, tying register and accumulator semantics together. Risks/study notes: many blocks intentionally reuse the same destination repeatedly, so understanding data flow requires following mutation order closely.
