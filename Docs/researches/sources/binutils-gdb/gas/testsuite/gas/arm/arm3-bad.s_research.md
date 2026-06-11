# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm3-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm3-bad.s`
Purpose: negative legacy `swp` constraints test. Important symbols/config: bad uses with identical base/dest regs. Dependencies: ARMv3 `swp` unpredictability/legality checks. Integration role: ensures assembler diagnoses invalid operand aliasing. Risks/study: tiny historical ISA edge case.
