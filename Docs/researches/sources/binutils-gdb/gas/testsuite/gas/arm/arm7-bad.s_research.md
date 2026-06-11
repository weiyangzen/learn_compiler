# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm7-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm7-bad.s`
Purpose: invalid `cbnz` use in ARM and Thumb state test. Important symbols/config: `.cpu cortex-a8`, `cbnz r0,.+6` in ARM then Thumb. Dependencies: state-specific opcode availability and range rules. Integration role: ensures ARM-state rejection and possibly Thumb-distance validation. Risks/study: small regression.
