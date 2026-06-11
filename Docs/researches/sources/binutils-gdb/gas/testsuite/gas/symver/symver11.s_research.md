# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver11.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver11.s`
Purpose: weak-symbol variant of the previous remove test, plus data reference through `.dc.a foo`. Important symbols/config: `.weak foo`, `.symver ... remove`, `.balign 8`, `.dc.a foo`. Dependencies/integration: versioning must coexist with weak binding and data relocation emission. Risks/study notes: reference emission after removal is the interesting edge.
