# Research: sources/binutils-gdb/gas/testsuite/gas/m32r/rela-1.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m32r/rela-1.s`
Purpose: relocation/emission test for calls and short branches across sections. Important symbols/config: `bl`, `bl.l`, `bl.s`, `bnez`, target `label` in `.text2`. Dependencies/integration: checks which relocations are produced for each branch width/form. Risks/study notes: section split is the important trigger.
