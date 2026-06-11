# Research: sources/binutils-gdb/sim/testsuite/mcore/sexth.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/sexth.s`
- Purpose: verifies sign-extension from halfword on MCore.
- Important symbols/configuration: builds `-32760` via `bgeni`/`addi`/`sexth` and via `bmaski`/`subi`/`not`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: comments mention `sext.b/sext.h` generically but only `sexth` is exercised here.
- Study notes: another compact equivalence-style test.
