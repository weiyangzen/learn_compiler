# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_s1.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_regmvlogi_mvbrsft_s1.s`
Purpose: exercises a long dependency chain where `CC` is seeded through `ASTAT = Rn`, then consumed by `IF CC` moves, `BITTST`, branches, shifts, MACs, and rotate/accumulator reads. Symbols/config: `# mach: bfin`, `start`, two independent test blocks, `CHECKREG`, and dense use of Blackfin DSP ops like `ROT`, `S2RND`, `A0.w`. Dependencies/integration: relies on `testutils.inc` macros and serves as a sequence-level simulator regression rather than an isolated opcode test. Risks/study notes: very stateful; bugs can hide in flag lifetime, branch-path selection, or interactions between logical flag setters and later DSP/shift instructions.
