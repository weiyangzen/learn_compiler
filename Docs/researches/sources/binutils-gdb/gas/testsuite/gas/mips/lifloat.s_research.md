# Research: sources/binutils-gdb/gas/testsuite/gas/mips/lifloat.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/lifloat.s`
Purpose: tests `li.d` and `li.s` macros with both GPR and FPR destinations for a nontrivial floating constant (`1.12345`). Important configuration is conditional extra `nop`s under `SVR4` and `XGOT` to normalize layout across targets; risk is target-dependent padding or different constant-pool addressing.
