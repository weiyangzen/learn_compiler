# Research: sources/binutils-gdb/sim/testsuite/mcore/lsri.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/lsri.s`
- Purpose: validates immediate-count logical shift right on MCore.
- Important symbols/configuration: same setup as `lsr.s` but uses `lsri r2,24`.
- Dependencies/integration: same harness as other MCore tests.
- Risks: only one immediate case.
- Study notes: useful pair with `lsr.s` to distinguish register vs immediate decoder paths.
