# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rlh_rnd.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rlh_rnd.s`
- Purpose/integration: Tests the `R?.L = Rx (RND)` / `R?.H = Ry (RND)` style transfer/rounding instructions that move rounded values from full data registers into selected halves. This is a narrower decode/format regression than the arithmetic-heavy files.
- Notables/risks/study notes: Important visible symbols are the simple `(... RND)` operand form and the paired writes assembling one 32-bit destination from two independently rounded sources. Risk is mostly decode/write-lane correctness: a simulator can easily round correctly but write the wrong half or wrong source.
