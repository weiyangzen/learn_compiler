# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-mt-err.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16e2-mt-err.s`
Feature-gating negative test for MT ASE instructions `evpe/dvpe` when either `mips16e2` or `mt` is disabled mid-file. It ensures GAS enforces the combined feature requirement rather than checking only one flag.
