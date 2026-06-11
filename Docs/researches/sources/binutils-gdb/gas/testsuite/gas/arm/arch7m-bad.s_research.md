# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch7m-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7m-bad.s`
Purpose: invalid ARMv7-M control instruction forms. Important symbols/config: `cpsie a`, `cpsie i,#0x10`, `cps #0x10`. Dependencies: v7-M privilege/control parser and operand legality checks. Integration role: rejects control modes not valid on M-profile. Risks/study: small but architecture-policy focused.
