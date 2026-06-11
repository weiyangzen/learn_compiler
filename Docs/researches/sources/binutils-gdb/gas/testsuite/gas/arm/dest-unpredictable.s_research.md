# Research: sources/binutils-gdb/gas/testsuite/gas/arm/dest-unpredictable.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/dest-unpredictable.s`
Purpose: warnings for destination-register aliasing in `mrrc/mrrc2`. Important symbols/config: duplicate destinations `r1,r1` vs valid mixed-register pairs, in ARM and Thumb. Dependencies: unpredictability warning logic. Integration role: distinguishes warning-worthy vs okay operand aliasing. Risks/study: comments summarize intended warning behavior.
