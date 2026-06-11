# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-pacbti-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-pacbti-bad.s`
Purpose: negative PACBTI-M operand validation. Important symbols/config: `bti`, bad `pacbti/aut/pac` using non-`r12/lr/sp` combinations. Dependencies: PACBTI-M instruction validator. Integration role: ensures strict register-role enforcement. Risks/study: tiny but security-extension specific.
