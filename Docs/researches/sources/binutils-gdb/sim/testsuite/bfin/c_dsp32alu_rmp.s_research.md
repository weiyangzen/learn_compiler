# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rmp.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rmp.s`
- Purpose/integration: Exercises `Rn = Rx -|+ Ry`, i.e. mixed parallel subtract/add across the two halfword lanes. It exists to verify lane-specific opcode semantics where one half subtracts and the other adds.
- Notables/risks/study notes: The later `(S)`, `(CO)`, and `(SCO)` sequences are the real edge cases because they combine asymmetric lane math with status-sensitive behavior. This file is best studied alongside `rmm`, `rpm`, and `rpp` to map the operator glyphs to lane-level arithmetic.
