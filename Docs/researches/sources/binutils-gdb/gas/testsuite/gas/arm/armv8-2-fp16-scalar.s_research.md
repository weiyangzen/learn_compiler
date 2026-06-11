# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-2-fp16-scalar.s`
Purpose: positive ARMv8.2 FP16 scalar instruction coverage. Important symbols/config: macros generating arithmetic, compare, select, convert, rounding, move, literal load/store forms with `.f16`. Dependencies: FP16 scalar opcode table, immediate formats, and `vldr.16/vstr.16`. Integration role: acceptance corpus for scalar FP16 syntax and encoding. Risks/study: macro structure shows supported operation classes clearly.
