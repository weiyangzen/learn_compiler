# Research: sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-2.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-2.s`
- Purpose: same hazard sequence as `hilo-hazard-1.s`, but for CPUs that should *not* fault on it.
- Important symbols/configuration: machine list limited to `vr5500 mips32 mips64`; expected output is plain `pass`.
- Dependencies/integration: same unseen include dependencies as the other HILO hazard tests.
- Risks: semantics are entirely in the shared include.
- Study notes: pair this with `-1` to understand how the testsuite partitions hazard behavior by ISA generation.
