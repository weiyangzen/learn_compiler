# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_mix.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_mix.s`
**Purpose:** Exercises mixed `dsp32mac` result-routing forms: single-half destinations, whole-register destinations, register-pair destinations, and mixed accumulator/update modes. **Symbols/config:** Highlights `(T)`, `(M)`, `(ISS2)`, `(TFU)`, `(IH)`, and `(S2RND)` syntax, plus comments about rounding/truncation and packing two results into one destination register. **Deps/integration:** Pure simulator conformance test built around `imm32`, MAC forms, and `CHECKREG`. **Risks/study notes:** Good “tour” file for encoding variety, but golden constants dominate; it checks end states, not intermediate architectural flags.
