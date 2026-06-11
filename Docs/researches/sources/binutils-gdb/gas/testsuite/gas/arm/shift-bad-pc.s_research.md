# Research: sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad-pc.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/shift-bad-pc.s`
Macro-generated negative matrix for data-processing and test instructions that use `pc` either as operand or as shift register (`lsr pc`). It depends on `.irp` macros to scale coverage and verifies that GAS rejects illegal PC-in-shifted-register combinations consistently across instruction families.
