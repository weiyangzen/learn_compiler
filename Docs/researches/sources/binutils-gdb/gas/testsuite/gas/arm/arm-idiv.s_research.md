# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv.s`
Purpose: positive IDIV extension coverage via different enablement methods. Important symbols/config: `.arch armv7-a` + `.arch_extension idiv`, then `.cpu cortex-a15`/`.cpu cortex-r5`. Dependencies: extension add/reset logic and CPU feature tables. Integration role: checks all enablement paths accept `udiv/sdiv`. Risks/study: concise feature-configuration reference.
