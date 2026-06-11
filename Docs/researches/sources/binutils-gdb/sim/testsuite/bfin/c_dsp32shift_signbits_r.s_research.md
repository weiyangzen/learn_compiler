# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_r.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_r.s`
- Purpose: exercises `SIGNBITS` on full 32-bit data registers, always writing the result into `.L` of various destination regs, including source/dest aliasing with `R0.L = SIGNBITS R0`.
- Key items: `# mach: bfin`, `.include "testutils.inc"`, `imm32`, `CHECKREG`, `pass`; inputs cover strongly negative, small positive, zero-leading, and all-ones patterns.
- Integration/risk/study: validates DSP32 shift/signbit decode and low-half writeback only; good alias coverage, but no flag/exception behavior is checked.
