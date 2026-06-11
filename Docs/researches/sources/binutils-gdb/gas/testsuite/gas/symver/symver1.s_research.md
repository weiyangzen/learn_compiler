# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver1.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver1.s`
Purpose: `.symver` coverage for triple-`@` and default-version forms. Important symbols/config: `.symver bar,bar@@@version1`, `foo@@@version1`, `foo1@@@version1`, `foo2@@version1`. Dependencies/integration: parser must distinguish hidden/default-version spellings and attach them to symbols correctly. Risks/study notes: dense directive matrix for version syntax edge cases.
