# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_a0alr.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_a0alr.s`
- Purpose: tests accumulator `A0` immediate left shift, arithmetic/logical right shift, and rotate, then reads back via `A0.w`.
- Key items: `A0.L/A0.H` packing, `A0 = A0 << imm`, `A0 >>> imm`, `A0 >> imm`, `ROT A0 BY imm`; raw `.dw` opcodes are used for 32-bit shift encodings.
- Integration/risk/study: important for accumulator datapath and assembler/decoder edge cases; comments are stale in places, so `CHECKREG` is the reliable oracle.
