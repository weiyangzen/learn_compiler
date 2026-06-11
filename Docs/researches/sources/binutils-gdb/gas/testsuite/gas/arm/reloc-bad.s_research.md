# Research: sources/binutils-gdb/gas/testsuite/gas/arm/reloc-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/reloc-bad.s`
Negative relocation syntax test: `ldr r0, 0` in Thumb and ARM mode without a valid literal/addressing form. Its role is to ensure GAS rejects raw absolute `0` operands in contexts that require a proper expression or bracketed form.
