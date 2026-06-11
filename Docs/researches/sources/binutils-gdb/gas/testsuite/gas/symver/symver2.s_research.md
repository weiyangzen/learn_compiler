# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver2.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver2.s`
Purpose: default-version alias test on referenced symbol `foo`. Important symbols/config: object `foo1`, `.long foo`, `.symver foo,foo@@version1`. Dependencies/integration: verifies `.symver` after a relocation reference still versions the symbol correctly. Risks/study notes: simpler baseline than later symver cases.
