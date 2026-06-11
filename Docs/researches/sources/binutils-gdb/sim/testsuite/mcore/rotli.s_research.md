# Research: sources/binutils-gdb/sim/testsuite/mcore/rotli.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/rotli.s`
- Purpose: checks rotate-left-immediate semantics on MCore.
- Important symbols/configuration: starts from all-ones, clears bits 0 and 1, rotates by 16, compares against a recomputed `0xfffcffff`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: only one rotate count/pattern.
- Study notes: simple but good for distinguishing rotate from shift semantics.
