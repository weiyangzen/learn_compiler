# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd20_p.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd20_p.s`
- Purpose/integration: Positive/add complement for `R?.L = ... (RND20)`, spanning self-add, pairwise add, and chained mixed-register sequences. It validates that low-half add and the RND20 mode interact correctly in the simulator.
- Notables/risks/study notes: The final blocks intentionally mix earlier computed values into later source positions, so they test data hazards in addition to arithmetic. Study the low 16-bit expectations, not the full word, because untouched high halves are carrying prior `imm32` state by design.
