# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v7-m-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mrs-msr-thumb-v7-m-bad.s`
Purpose: negative Thumb v7-M system-register naming test. Important symbols/config: illegal `mrs cpsr/spsr`, bad `msr` field names like `xpsr_nncvq`, and forbidden `cpsr_f`. Dependencies: M-profile register-name validator. Integration role: rejects A-profile names on M-profile. Risks/study: tight negative corpus.
