# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6.s`
Literal-constant materialization test on Thumb ARMv6 using repeated `ldr =imm` pseudo-ops for several constants, then `.pool`. It checks how GAS expands constants on an architecture without the richer ARMv6T2 immediate-move options.
