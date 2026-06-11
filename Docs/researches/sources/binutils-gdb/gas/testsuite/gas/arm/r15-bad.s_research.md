# Research: sources/binutils-gdb/gas/testsuite/gas/arm/r15-bad.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/r15-bad.s`
Negative test enumerating many instructions that illegally use `r15`/`pc` in destination, source, accumulator, or address positions (`mul`, `mla`, `sml*`, `qadd*`, `clz`, `umaal`, `strex`, `ssat*`, `rev`, `ldrex`, `swp`, etc.). Its integration role is diagnostic validation for PC-forbidden operand rules; study it as a matrix of operand-position checks and watch for assembler over-permissiveness.
