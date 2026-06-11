# Research: sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-cannot-fix-far-ldm.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-cannot-fix-far-ldm.s`
Purpose: negative STM32L4xx erratum case where some `ldm.w` patterns cannot be safely rewritten. Role: linker should warn and leave unsafe instruction unchanged rather than emitting a wrong fixup.
