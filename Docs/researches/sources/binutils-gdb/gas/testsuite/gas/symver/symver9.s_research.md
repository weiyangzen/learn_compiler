# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver9.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver9.s`
Purpose: tests `remove` on non-default version while keeping a default version. Important symbols/config: `foo@@version2` and `foo@version1,remove`. Dependencies/integration: version pruning semantics. Risks/study notes: default/non-default interplay is the key check.
