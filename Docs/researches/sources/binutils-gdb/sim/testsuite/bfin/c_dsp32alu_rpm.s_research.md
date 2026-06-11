# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rpm.s

Source group: `group-000645-8c8841933420`
Grouped report: `Docs/researches/groups/group-000645-8c8841933420_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32alu_rpm.s`
- Purpose/integration: Tests parallel add/subtract `Rn = Rx +|- Ry`, where one halfword lane adds and the other subtracts. This is ISA coverage for a distinct packed-lane opcode family, not just syntactic variation.
- Notables/risks/study notes: The modifier-heavy tail (`S`, `CO`, `SCO`) is the risky part because carry/saturation semantics must be applied lane-wise and in the correct direction. Expected outputs often look nonintuitive as full 32-bit values; interpret them as packed 16-bit lane results.
