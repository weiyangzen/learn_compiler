# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/blebug.s`
- Purpose: `ble` relocation regression with imported millicode symbol.
- Important symbols/configuration: Imports `$$dyncall,MILLICODE`; emits `ldil L%$$dyncall,%r2` then `ble R%$$dyncall(%sr4,%r2)`.
- Dependencies/integration: Tests paired `L%`/`R%` relocation handling for branch-and-link external calls.
- Risks/study notes: Small but central for call relocation encoding.
