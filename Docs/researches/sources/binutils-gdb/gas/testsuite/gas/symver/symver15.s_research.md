# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver15.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver15.s`
Purpose: simple multi-version alias test with two non-default versions for `foo`. Important symbols/config: `.symver foo,foo@version1` and `.symver foo,foo@version2`. Dependencies/integration: multiple version aliases on an undefined/base symbol. Risks/study notes: likely checks that GAS records both without needing a concrete definition here.
