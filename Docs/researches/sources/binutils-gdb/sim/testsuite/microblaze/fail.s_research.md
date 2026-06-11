# Research: sources/binutils-gdb/sim/testsuite/microblaze/fail.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/microblaze/fail.s`
- Purpose: MicroBlaze negative smoke test with explicit expected status/output.
- Important symbols/configuration: metadata asserts `status: 1` and `output: fail\n`.
- Dependencies/integration: depends on [`testutils.inc`](sources/binutils-gdb/sim/testsuite/microblaze/testutils.inc).
- Risks: minimal coverage, but useful to validate harness status/output matching.
- Study notes: better specified than many `xerror` tests because it declares both exit status and text.
