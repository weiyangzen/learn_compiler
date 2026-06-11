# Research: sources/binutils-gdb/sim/testsuite/mcore/lsr.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/lsr.s`
- Purpose: validates register-count logical shift right on MCore.
- Important symbols/configuration: constructs `-1` with `bmaski r2,32`, shift count `24` in `r3`, compares result to an 8-bit mask in `r1`.
- Dependencies/integration: uses [`testutils.inc`](sources/binutils-gdb/sim/testsuite/mcore/testutils.inc).
- Risks: single case only; no edge counts.
- Study notes: concise targeted instruction regression.
