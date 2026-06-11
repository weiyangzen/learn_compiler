# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/reduce.s`
- Purpose: Relocation reduction around a stored procedure label and direct call.
- Important symbols/configuration: Defines `foo` with `ARGW0=FR`; literal `LC$0000` contains `.word P%foo`; `bar` loads that word then directly `bl foo,%r2`.
- Dependencies/integration: Tests whether seemingly redundant or reducible function relocations are simplified correctly.
- Risks/study notes: Useful for contrasting procedure-label data with direct call relocations in one file.
