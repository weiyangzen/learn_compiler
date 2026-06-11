# Research: sources/binutils-gdb/gas/testsuite/gas/arm/attr-order.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/attr-order.s`
Purpose: attribute ordering test. Important symbols/config: `.cpu arm7tdmi` plus tags 63, `Tag_nodefaults`, `Tag_also_compatible_with`, `Tag_T2EE_use`, `Tag_conformance`, `Tag_Virtualization_use`. Dependencies: attribute sorting/emission order logic. Integration role: ensures serialized attributes follow ABI-required ordering. Risks/study: comment states exact intent.
