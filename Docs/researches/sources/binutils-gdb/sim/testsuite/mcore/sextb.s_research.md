# Research: sources/binutils-gdb/sim/testsuite/mcore/sextb.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/sextb.s`
- Purpose: verifies sign-extension from byte on MCore.
- Important symbols/configuration: synthesizes `-120` two ways: via `bgeni`/`addi`/`sextb` and via `movi`/`not`, then compares.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: single representative negative input.
- Study notes: idiomatic demonstration of deriving expected values without hard-coding a literal negative immediate.
