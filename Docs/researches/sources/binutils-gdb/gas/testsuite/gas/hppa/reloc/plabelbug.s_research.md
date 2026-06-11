# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/plabelbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/reloc/plabelbug.s`
- Purpose: Procedure-label (`P%`) relocation coverage.
- Important symbols/configuration: Data symbol `f` stores two `.word P%abort` entries; `main` calls `printf` after `__main`.
- Dependencies/integration: Imports `abort`, `printf`, `__main`; tests emission of procedure label relocations into data.
- Risks/study notes: Important on HPPA where function pointers/procedure labels can differ from raw code addresses.
