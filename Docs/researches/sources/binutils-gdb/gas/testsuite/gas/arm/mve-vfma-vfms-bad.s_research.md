# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfma-vfms-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vfma-vfms-bad.s`
Negative test for vector FMA/FMS families, rejecting `sp/pc`, bad widths, unsupported scalar/vector combinations, and IT/VPST misuse. Because these mnemonics overlap scalar/VFP naming, the reject cases are important for disambiguation.
