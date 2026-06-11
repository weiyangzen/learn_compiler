# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch2.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v9branch2.s`
Purpose: overflow-diagnostic setup for `brz,pt` forward distance. Important symbols/config: `.skip (128 * 1024 - 12)` around label `1`. Dependencies/integration: branch range checker should reject a just-too-large displacement. Risks/study notes: paired with `v9branch1.s` for limit comparison.
