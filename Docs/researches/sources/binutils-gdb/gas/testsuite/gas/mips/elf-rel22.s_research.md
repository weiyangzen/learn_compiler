# Research: sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel22.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/elf-rel22.s`
Expression-folding test combining `.eqv` constants with nested `%lo/%neg/%gp_rel(...)` operators, both before and after symbol/constant definitions. It is useful for studying when GAS requires symbol finalization vs when it can fold early constants.
