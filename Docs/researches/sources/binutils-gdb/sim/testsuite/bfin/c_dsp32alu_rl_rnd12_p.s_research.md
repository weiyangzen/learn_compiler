# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd12_p.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd12_p.s`
- Purpose/integration: Positive/add variant of low-half `(RND12)` testing, again with clean `ASTAT` setup and many saturation-heavy cases. It checks that rounded add into `R?.L` obeys the Blackfin halfword rules under both direct and chained usage.
- Notables/risks/study notes: Several expected results preserve nontrivial non-saturated values (`0xc501`, `0xb10f`, `0xcf73`), which are useful for separating “always clamp” bugs from true rounding bugs. Dependency-wise this is still only `testutils.inc` plus simulator support for `# mach: bfin`.
