# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver10.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver10.s`
Purpose: tests `.symver ... ,remove` on a global object plus coexistence with a non-default version. Important symbols/config: `foo`, `foo@@version2,remove`, `foo@version1`. Dependencies/integration: version-node creation and symbol removal semantics. Risks/study notes: ABI-visible; removal behavior is easy to regress.
