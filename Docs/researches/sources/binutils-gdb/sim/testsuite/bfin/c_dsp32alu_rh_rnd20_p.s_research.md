# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd20_p.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rh_rnd20_p.s`
- Purpose/integration: Companion to the previous file for `R?.H = Rx + Ry (RND20)`, exercising rounded add into high halves across simple and chained dependency cases. It validates that the simulator implements the `dsp32alu` positive path consistently under rounding.
- Notables/risks/study notes: The final mixed block uses interleaved destinations/sources (`R6.H`, `R1.H`, `R5.H`, etc.), so it also stresses scoreboard/order semantics. Repeated full `imm32` setup plus `# mach: bfin`/`testutils.inc` makes it a pure architectural regression, not a behavioral benchmark.
