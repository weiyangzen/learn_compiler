# Research: sources/binutils-gdb/gas/testsuite/gas/symver/symver12.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/symver/symver12.s`
Purpose: tests ordering of `.symver` directives before the symbol definition. Important symbols/config: `foo@@VERS_2`, `foo@VERS_1`, `foo@VERS_2`, then global function `foo`. Dependencies/integration: deferred symbol-version attachment and default/non-default coexistence. Risks/study notes: order sensitivity is the key behavior under test.
