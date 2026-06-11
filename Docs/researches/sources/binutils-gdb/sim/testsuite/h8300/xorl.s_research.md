# Research: sources/binutils-gdb/sim/testsuite/h8300/xorl.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/xorl.s`
- Purpose: covers 32-bit XOR immediate/register forms for H8H/S/SX, with H8SX-only 16-bit immediate encoding.
- Important symbols/configuration: `xor_l_imm16` is H8SX-only; `xor_l_imm32` and `xor_l_reg` are common to 32-bit-capable targets.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); mainly assembler syntax and datapath verification.
- Risks: flag semantics are not asserted. The comment says `|` once where XOR is intended.
- Study notes: compact width-specific companion to `xorb.s`/`xorw.s`; useful for immediate-encoding availability, not for addressing-mode coverage.
