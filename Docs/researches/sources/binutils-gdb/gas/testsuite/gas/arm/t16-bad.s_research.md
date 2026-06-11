# Research: sources/binutils-gdb/gas/testsuite/gas/arm/t16-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/t16-bad.s`
Large negative Thumb-1 file built with macros to enumerate operations that ARM allows but 16-bit Thumb does not: high registers, shifted operands, unsupported immediates, invalid ldst forms, bad LDM/STM/PUSH/POP lists, conditional suffixes, and multiply corner cases. It is an encoding-selection/diagnostic stress test for the narrow Thumb ISA.
