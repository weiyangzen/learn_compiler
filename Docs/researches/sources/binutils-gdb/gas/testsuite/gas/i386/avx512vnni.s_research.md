# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vnni.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vnni.s`
Purpose: positive test for zmm `AVX512VNNI` dot-product instructions. It covers `vpdpwssd`, `vpdpwssds`, `vpdpbusd`, and `vpdpbusds` with mask/zero variants, memory operands, and scalar-broadcast forms, so it stresses tuple-type rules and operand ordering in both syntaxes. Main risk is confusion between accumulate destination and multiplicand sources.
