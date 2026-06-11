# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/adr_1.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/adr_1.s`
- Purpose: boundary/error-oriented test for `adr` immediate range handling.
- Important symbols/configuration: single `adr x1, bar + 0x80000000`.
- Dependencies: AArch64 relocation/expression validation for `adr`.
- Integration role: likely intended to provoke range checking around a large addend rather than general instruction coverage.
- Risks: without companion `.l`/`.d` files here, exact expected diagnostic is external.
- Study notes: this is a focused edge-case file, not a functional matrix.
