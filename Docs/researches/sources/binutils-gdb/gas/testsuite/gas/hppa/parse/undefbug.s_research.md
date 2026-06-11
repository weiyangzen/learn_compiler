# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/undefbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/undefbug.s`
- Purpose: Undefined symbol reference handling.
- Important symbols/configuration: `bl somewhere,%r2` with delay-slot `nop`.
- Dependencies/integration: Tests forward/undefined call symbol relocation emission.
- Risks/study notes: Minimal but important for undefined external symbol diagnostics/relocs.
