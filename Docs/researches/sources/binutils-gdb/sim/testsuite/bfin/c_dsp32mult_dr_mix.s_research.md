# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_mix.s

Source group: `group-000646-b6c8b9b5c449`
Grouped report: `Docs/researches/groups/group-000646-b6c8b9b5c449_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mult_dr_mix.s`
**Purpose:** Mixed-mode sampler for direct-register multiply instructions across default, `(IS)`, `(FU)`, `(IU)`, `(TFU)`, `(IH)`, `(ISS2)`, and `(T)` forms. **Symbols/config:** Organized as themed blocks with comments naming default mode, signed integer mode, unsigned mode, and rounding mode; later blocks intentionally mix modifier types within a short sequence. **Deps/integration:** Broad semantic regression and a good reference file for the instruction family. **Risks/study notes:** High coverage density means high diagnostic ambiguity; treat it as a cross-check, not the first file to debug.
