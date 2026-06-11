# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/r_no_reloc.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/r_no_reloc.s`
- Purpose: Case where some expressions should not leave relocations in the final object.
- Important symbols/configuration: Large data object `s`, simple function `g`, and data symbol `l` containing `.WORD P'g`; includes copyright/version metadata.
- Dependencies/integration: Uses procedure-label syntax with a quoted selector form and exports both data and entry symbols.
- Risks/study notes: The filename suggests checking relocation suppression/reduction rather than just parsing.
