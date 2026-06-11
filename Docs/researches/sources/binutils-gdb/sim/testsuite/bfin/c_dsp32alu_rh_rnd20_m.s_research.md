# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd20_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd20_m.s`
- Purpose/integration: Tests `R?.H = Rx - Ry (RND20)` behavior for high-half destinations, covering zeroing, positive/negative deltas, and mixed-source sequences. This is simulator ISA coverage for the Blackfin rounded halfword subtract path.
- Notables/risks/study notes: Uses only straight-line blocks with full register reinitialization and `CHECKREG` assertions, so each block isolates one encoding family. Study the expected high halves as the key artifact: they encode `RND20` semantics, sign handling, and whether the simulator leaves the low 16 bits untouched.
