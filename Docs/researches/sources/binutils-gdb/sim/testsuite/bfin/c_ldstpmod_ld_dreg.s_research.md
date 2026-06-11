# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dreg.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dreg.s`
Exercises Blackfin post-modify 32-bit loads into `R0..R6` using different base pointer registers (`P1..P5`, `SP`, `FP`) and different post increments. Important symbols are `loadsym`, `CHECKREG`, the `DATA_ADDR_*` tables, and the save/restore dance through `I0/I2` so `P3`/`SP` can be reused as loader temporaries. Dependency is the Blackfin simulator plus `testutils.inc`; integration-wise this is a decode/addressing-mode conformance test for `[...] = [ Pbase ++ Preg ]`. Main risk is subtle dependence on update order and pointer aliasing; study it by tracing each base register reset before the next block.
