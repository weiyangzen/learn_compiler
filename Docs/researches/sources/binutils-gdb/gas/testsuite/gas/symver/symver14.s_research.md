# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver14.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver14.s`
Purpose: negative/edge test for multiple triple-`@` version assignments on one symbol. Important symbols/config: global `foo` with `.symver foo,foo@@@version1` and `.symver foo,foo@@@version2`. Dependencies/integration: conflict handling in version alias generation. Risks/study notes: ambiguous defaults are the core issue.
