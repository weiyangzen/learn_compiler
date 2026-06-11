# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-barrier.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-barrier.s`
Purpose: new ARMv8 acquire-load barrier operand acceptance. Important symbols/config: `dsb/dmb ld/ishld/nshld/oshld` in lower/upper case. Dependencies: barrier-qualifier parser. Integration role: ensures newer barrier domain keywords are accepted. Risks/study: case-insensitivity is explicitly covered.
