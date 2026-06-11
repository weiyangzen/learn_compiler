# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_lo.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_lo.s`
Mirror of the previous file for `Rm.L` stores and low-half readback. It uses the same staggered pointer setup and patterned `imm32` values, but now expected registers prove the simulator stored the low 16 bits and preserved upper halves on reload. Main risk is confusion from reusing the same memory tables across multiple phases; study each phase independently.
