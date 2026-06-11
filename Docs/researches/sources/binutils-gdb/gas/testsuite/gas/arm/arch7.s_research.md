# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch7.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch7.s`
Purpose: ARMv7/v7-M instruction coverage across ARM and Thumb. Important symbols/config: `pli`, barrier ops, `sdiv/udiv`, many `mrs/msr` special-register forms, `svc`. Dependencies: architecture switches `.arch armv7r` then `.arch armv7m`, ARM/Thumb mode changes, system register name parsing. Integration role: high-value coverage for v7-era instruction and system register additions. Risks/study: mixed-architecture file; treat each mode block separately.
