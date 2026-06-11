# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-nofp-armv8_3.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-nofp-armv8_3.s`
Feature-gating negative test for `-march=armv8.3-a+nofp`, showing FP-dependent instructions like `fneg` and `fjcvtzs` should fail while unrelated integer/PAUTH examples illustrate mixed feature space. It ensures `nofp` suppresses FP-derived v8.3 additions too.
