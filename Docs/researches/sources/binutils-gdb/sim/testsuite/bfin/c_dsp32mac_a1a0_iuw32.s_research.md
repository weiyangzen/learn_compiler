# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0_iuw32.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32mac_a1a0_iuw32.s`
- Purpose/integration: Extends the dual-accumulator MAC tests across integer signed `(IS)`, unsigned/fraction `(FU)`, mix mode `(M)`, and wide-result `(W32)` combinations. This is the main mode-cross-product stress test for `A1`/`A0`.
- Notables/risks/study notes: It is densely packed with mode suffixes, so decoding the mode matrix is more important than following any single arithmetic chain. The later sections labeled “MNOP & w32” and mixed-mode cases are especially valuable for finding simulator bugs in mode dispatch rather than multiplier datapath math.
