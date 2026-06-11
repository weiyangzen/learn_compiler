# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-hi16-orphan-addend.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-hi16-orphan-addend.s`
Purpose: checks `%hi/%lo`, `%dtprel_hi/%lo`, and `%tprel_hi/%lo` with nontrivial addends across normal MIPS and alternate ISA mode (`micromips` or `mips16`) functions. Important symbols are `fun1`-`fun4`, `var1`-`var3`; risk is hi/lo relocation pairing when the high part appears “orphaned” across mode changes or when addends require carry adjustment.
