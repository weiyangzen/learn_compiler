# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-3.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad-3.s`
Purpose: negative implicit IT/conditional usage on unsupported arch. Important symbols/config: `.arch armv6`, Thumb `moveq/movne` using high regs. Dependencies: conditional Thumb instruction restrictions and lack of IT on older arch. Integration role: ensures assembler rejects unsupported conditionals in Thumb on v6. Risks/study: both condition handling and high-reg form matter.
