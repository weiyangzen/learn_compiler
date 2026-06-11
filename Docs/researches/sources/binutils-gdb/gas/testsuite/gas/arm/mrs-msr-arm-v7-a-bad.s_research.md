# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-arm-v7-a-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-arm-v7-a-bad.s`
Purpose: negative ARMv7-A PSR namespace test. Important symbols/config: illegal `mrs apsr_nzcvq`, `mrs iapsr`, `msr iapsr`, `msr apsr`. Dependencies: A-profile special-register naming restrictions. Integration role: rejects M-profile-only names/forms in ARM-state A-profile. Risks/study: compact.
