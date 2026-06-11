# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/membar.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/membar.s`
Purpose: tests `membar` immediate and symbolic mask syntax. Important symbols/config: numeric masks `0`, `127`, and ORed tokens like `#Sync|#MemIssue|...`. Dependencies/integration: parser must fold symbolic barrier masks correctly. Risks/study notes: symbolic mask grammar is the important coverage.
