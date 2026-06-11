# Research: sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshlc-bad.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/mve-vshlc-bad.s`
Negative `vshlc` file rejecting zero/out-of-range immediates, `sp/pc`, and illegal IT/VPST conditioning. This instruction has a very narrow scalar-GPR signature, so the file mostly protects operand-class checks.
