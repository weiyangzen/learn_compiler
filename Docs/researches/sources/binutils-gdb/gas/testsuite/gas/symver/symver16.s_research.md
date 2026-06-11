# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver16.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver16.s`
Purpose: versioning-with-remove test for both global and undefined symbols plus address constants. Important symbols/config: defined object `foo`, undefined/global `bar`, both versioned with `remove`, and `.dc.a foo/.dc.a bar`. Dependencies/integration: relocation generation to removed-version symbols and mixed definition states. Risks/study notes: unusually rich edge-case mix.
