# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/opc-i.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/opc-i.s`
Purpose: generated IA-64 integer/special-instruction fixture, plus SDM 2.1 `hint` and SDM 2.2 `tf.*` additions. Dependencies/integration: exercises packed multiply/mix/pack/unpack ops, shifts, `dep`/`extr`, special-register moves (`pr`, `pr.rot`, `b0`), predicate tests (`tbit`, `tnat`, `tf`), and branch-target materialization via `mov b3 = r4, .L*`. Risks/study notes: operand legality around bitfield widths/positions and `pr.rot` immediates is the main edge area; the comment about IAS-compatible template selection explains the inserted `nop.m`/`nop.f`.
