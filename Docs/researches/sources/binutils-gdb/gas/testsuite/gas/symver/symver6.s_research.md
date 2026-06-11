# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver6.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver6.s`
Purpose: version-alias test where `foo1` is aliased to both default and non-default versioned names of `foo`. Important symbols/config: `.symver foo1,foo@@version1` and `.symver foo1,foo@version1`. Dependencies/integration: aliasing one base symbol to versioned names of another. Risks/study notes: conflict/default handling is the interesting behavior.
