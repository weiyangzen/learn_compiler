# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_preg.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstidxl_st_preg.s`
Purpose: indexed 32-bit stores of pointer-register values. Important symbols: pointer sources are set with both short `(X)` forms and full `imm32`, then stored through `P1/P2/P3/P4/P5/FP/SP`-relative indexed addresses and read back into `R` registers. Integration role: checks that pointer-register stores use ordinary 32-bit payload semantics and that indexed addressing works with pointer-register sources as well as data-register sources. Risks/study notes: the test leans on repeated rebasing of `P3`/`SP`; unlike byte/halfword variants, any truncation bug would be visible here.
