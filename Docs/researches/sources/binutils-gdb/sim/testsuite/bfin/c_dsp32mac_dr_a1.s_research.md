# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_dr_a1.s`
- Purpose/integration: High-half writeback analogue of `dr_a0`, using forms like `R0.H = ( A1 += ... ), A0 = ...`. It validates simultaneous accumulator update and high-half GPR extraction.
- Notables/risks/study notes: The destination half changes from `.L` to `.H`, so the file is especially useful for testing write-lane selection bugs. Many blocks intentionally mix `A1`-based writeback with `A0` updates in the same line, making side-effect ordering the main risk.
