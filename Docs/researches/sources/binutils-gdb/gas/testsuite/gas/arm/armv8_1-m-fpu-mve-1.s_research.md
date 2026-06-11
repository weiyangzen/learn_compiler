# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpu-mve-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8_1-m-fpu-mve-1.s`
Purpose: feature-combination smoke test with MVE and SP-only FPU. Important symbols/config: `.arch armv8.1-m.main`, `.arch_extension mve`, `.fpu fpv5-sp-d16`, `vadd.i32`. Dependencies: coexistence of MVE and SP FPU config. Integration role: proves integer MVE remains available with SP-only FPU. Risks/study: tiny configuration test.
