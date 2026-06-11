# Research: sources/binutils-gdb/sim/testsuite/iq2000/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/iq2000/testutils.inc`
- Purpose: IQ2000 test harness macros for startup, write-based `pass`/`fail`, and `exit`.
- Important symbols/configuration: uses `syscall` with trap function IDs in `r4`; `pass`/`fail` construct string addresses via `%hi/%lo`; `start` only emits `_start`.
- Dependencies/integration: included by IQ2000 tests; encodes the simulator’s syscall ABI assumptions directly in assembly.
- Risks: macros place message strings in `.data` inside expansion sites, which is fine for tiny tests but can surprise layout-sensitive code.
- Study notes: demonstrates architecture-specific harness minimalism compared with the richer H8 macro layer.
