# Research: sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f-3.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/loongson-2f-3.s`
Purpose: targeted test for the Loongson 2F jump-instruction workaround, using `j`, `jr`, `jalr`, and `j` to an external label under `.set noreorder`. Important configuration includes `.set noat` around `jr $1`; risk is hazard workaround insertion interfering with raw encoding or register-usage rules.
