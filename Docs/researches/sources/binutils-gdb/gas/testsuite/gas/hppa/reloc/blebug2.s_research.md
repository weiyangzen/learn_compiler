# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug2.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug2.s`
- Purpose: Absolute-address `ble` relocation case.
- Important symbols/configuration: Uses numeric target `0xc0001004` with `ldil L%...` and `ble R%...(%sr7,%r1)`.
- Dependencies/integration: Tests selector handling on raw constants instead of symbols.
- Risks/study notes: Useful contrast with symbol-based `blebug.s`.
