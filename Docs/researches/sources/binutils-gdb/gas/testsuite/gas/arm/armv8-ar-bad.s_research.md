# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar-bad.s`
Purpose: negative ARMv8-A/R system/memory-instruction validation. Important symbols/config: deprecated `swp`, bad `mcr/mrc`, `setend`, invalid `hlt` immediates/conditions, invalid `stl/stlex*/lda/ldaex*` use of `pc`/bad regs in ARM and Thumb. Dependencies: ARMv8 deprecations, memory-ordering op constraints, state-specific `hlt`. Integration role: strong negative coverage for new acquire/release instruction rules. Risks/study: comments group rejected families clearly.
