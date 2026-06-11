# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver17.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver17.s`
Purpose: mixed triple-`@` and single-`@` version alias test without a definition. Important symbols/config: `.symver foo,foo@@@version1` and `.symver foo,foo@version2`. Dependencies/integration: directive parser and version-alias bookkeeping for undefined symbols. Risks/study notes: compact ambiguous-state test.
