# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/slot2.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/slot2.s`
Purpose: tests slot-2 placement rules for `br.cloop.sptk` under `.explicit` bundling in `.mib` and `.mbb` templates. Dependencies/integration: assembler must reject or accept based on actual slot position within the bundle. Risks/study notes: label typo/absence (`start`) suggests this is syntax/slot validation, not linkable control flow.
