# Research: sources/binutils-gdb/gas/testsuite/gas/arm/itblock.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/itblock.s`
Purpose: helper macro file defining all-true IT blocks. Important symbols/config: macro `itblock num cond=""` emits `it/itt/ittt/itttt`. Dependencies: macro language, conditional assembly, `.it` directive. Integration role: reusable support file for other tests. Risks/study: no direct instructions besides IT emission.
