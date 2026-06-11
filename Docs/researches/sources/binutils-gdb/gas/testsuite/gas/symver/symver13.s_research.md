# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver13.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver13.s`
Purpose: tests `.symver` directives after definition, combined with `.hidden foo`. Important symbols/config: `foo@VERS_2`, `foo@@VERS_2`, `foo@VERS_1`, `.hidden`. Dependencies/integration: versioning must interact correctly with visibility changes. Risks/study notes: another ordering/attribute-combination regression guard.
