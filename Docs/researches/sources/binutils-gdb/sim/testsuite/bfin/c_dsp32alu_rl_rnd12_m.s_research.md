# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd12_m.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rl_rnd12_m.s`
- Purpose/integration: Tests low-half rounded subtract `R?.L = Rx - Ry (RND12)` with explicit `ASTAT` reset before execution. It focuses on the architectural rounded-halfword subtract path and its saturation/clamping behavior into low halves.
- Notables/risks/study notes: Expected values show pervasive `0x7FFF`/`0x8000` low-half outcomes, so this is mostly a boundary-condition regression rather than a broad arithmetic sample. Because sources and destinations are often the same register family, a bad implementation can fail either on rounding or on destructive write sequencing.
