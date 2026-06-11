# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/br-isac.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/br-isac.s`
Purpose: further ISA-level feature test including `stldsr`. Important symbols/config: same branch sequence plus `stldsr #1234`. Dependencies/integration: validates another instruction becoming legal at a later ISA level. Risks/study notes: the branch lines are control; `stldsr` is the differentiator.
