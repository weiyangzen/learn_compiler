# Research: sources/binutils-gdb/gas/testsuite/gas/arm/ldr-global.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/ldr-global.s`
Purpose: PC-relative loads from global objects in same text segment. Important symbols/config: `.arch armv7-a`, `.fpu vfp`, ARM `ldr/ldrsh/vldr`, Thumb `ldr/ldr.n/vldr/ldr.w`, global `bar`. Dependencies: relocation forcing logic for global symbols in same section. Integration role: regression for `arm_force_relocation` behavior. Risks/study: comment points directly to implementation hook.
