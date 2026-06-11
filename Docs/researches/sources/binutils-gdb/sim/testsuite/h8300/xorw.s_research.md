# Research: sources/binutils-gdb/sim/testsuite/h8300/xorw.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/xorw.s`
- Purpose: verifies 16-bit XOR immediate and register forms on non-`h8300` H8 variants.
- Important symbols/configuration: `xor_w_imm16` is gated by `sim_cpu`; `xor_w_reg` is common. Checks both word register and enclosing extended register views.
- Dependencies/integration: relies on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc).
- Risks: like other simple arithmetic suites here, CCR behavior is not tested.
- Study notes: useful as a minimal example of how the tests expect upper halves of `erN` to remain unchanged when only `rN` is written.
