# Research: sources/binutils-gdb/sim/testsuite/h8300/subs.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/subs.s`
- Purpose: validates the special `subs` instruction, which subtracts small fixed constants from 32-bit registers without affecting condition codes.
- Important symbols/configuration: only forms `#1`, `#2`, `#4` are tested, matching the documented encoding comments. Entire file is gated by `sim_cpu` because `h8300` lacks 32-bit registers.
- Dependencies/integration: built on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/h8300/testutils.inc); specifically checks the “flags unchanged” contract via `test_cc_clear`.
- Risks: narrow scope by design; no negative/borrow edge cases beyond the fixed `0xa5a5a5a5` seed.
- Study notes: good example of a compact semantic regression focused on a single architectural invariant rather than exhaustive operand modes.
