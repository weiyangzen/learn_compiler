# Research: sources/binutils-gdb/sim/testsuite/h8300/subl.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/subl.s`
- Purpose: covers `sub.l` immediate and register forms for 32-bit-capable H8 targets, with H8SX-only short immediates.
- Important symbols/configuration: H8SX-only `sub_l_imm3` and `sub_l_imm16`; common `sub_l_imm32` and `sub.l.reg`. Labels emphasize operand-width encoding differences rather than addressing modes.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); exercises assembler immediate syntax variants (`#7:3`, `#0x1111:16`, full 32-bit immediates).
- Risks: CCR verification is explicitly missing throughout, so flag semantics are untested. The label `sub.l.reg` is stylistically unusual but valid for gas local symbol naming.
- Study notes: concise file for ISA-availability boundaries: plain `h8300` excluded, H8SX extends immediate encodings beyond older cores.
