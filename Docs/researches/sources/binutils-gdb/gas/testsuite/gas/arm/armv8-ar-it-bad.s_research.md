# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-it-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-it-bad.s`
Purpose: deprecation/warning coverage for IT blocks on ARMv8-A/R Thumb. Important symbols/config: wide instructions in IT, multi-instruction IT blocks, auto-generated IT blocks, deprecated 16-bit instructions inside IT, SP/PC add/sub cases. Dependencies: deprecation warning logic, auto-IT, Thumb encoding classification. Integration role: policy-level regression beyond pure legality. Risks/study: comments describe which patterns should warn vs remain valid.
