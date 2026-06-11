# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exportbug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/exportbug.s`
- Purpose: Minimal `.EXPORT` parse case.
- Important symbols/configuration: Only `.EXPORT main,ENTRY,PRIV_LEV=3,RTNVAL=GR`.
- Dependencies/integration: Tests that export metadata can stand alone without a body in this input.
- Risks/study notes: Pure directive parsing; any failure is in keyword/value handling.
