# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver7.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver7.s`
Purpose: visibility-attribute test on versioned symbols. Important symbols/config: `foo@@version2,local` and `foo@version1,hidden` on a defined global object. Dependencies/integration: `.symver` attribute modifiers (`local`, `hidden`). Risks/study notes: visibility layering with default version selection is subtle.
