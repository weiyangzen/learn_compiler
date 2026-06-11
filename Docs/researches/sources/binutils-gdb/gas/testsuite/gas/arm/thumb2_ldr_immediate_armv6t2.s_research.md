# Research: sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6t2.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/thumb2_ldr_immediate_armv6t2.s`
Same pseudo-literal coverage on ARMv6T2, now including high registers `r8` and `r9`. It verifies that GAS upgrades to better encodings when the architecture allows them and still emits/load-pools correctly for high registers.
