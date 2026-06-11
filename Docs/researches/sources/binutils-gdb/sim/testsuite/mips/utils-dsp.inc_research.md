# Research: sources/binutils-gdb/sim/testsuite/mips/utils-dsp.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/utils-dsp.inc`
- Purpose/config: macro library for MIPS DSP ASE tests, centered on setting DSP control state, executing one instruction, and asserting result/control-register effects. It abstracts both GPR-result ops and accumulator-based ops.
- Key symbols/deps/integration/risks: `dsp_assert` is the primitive; higher-level macros like `dspck_dstio`, `dspck_astio`, `dspck_wrdsp`, `dspck_bposge32` encode common verification patterns. Integration role is test compression for DSP suites; risk is large clobber sets (`$4-$7`, `$ac*`) and broad macro surface, which can hide operand-order or flag-mask mistakes.
