# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-idiv-bad.s`
Purpose: negative test that `sdiv` is unavailable without IDIV extension. Important symbols/config: plain `.arm` `sdiv r0,r0,r0`. Dependencies: architecture/extension gating. Integration role: ensures assembler does not silently accept IDIV on insufficient targets. Risks/study: minimal.
