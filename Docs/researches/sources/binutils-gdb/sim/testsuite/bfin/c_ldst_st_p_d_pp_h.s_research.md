# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp_h.s

Source group: `group-000650-e294890a4f34`
Grouped report: `Docs/researches/groups/group-000650-e294890a4f34_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d_pp_h.s`
Purpose: self-checking Blackfin test for `W [Pn ++] = Rm`, specifically halfword stores with post-increment by 2. Important symbols/configuration: `# mach: bfin`, `testutils.inc`, `INIT_R_REGS`, `imm32`, `loadsym`, and dense `CHECKREG` readback after resetting `P5/P1/P2/P4/FP`; the readback uses full-word loads, so it validates halfword placement and endianness, not just pointer advance. Integration role: simulator ISA regression for pointer-postincrement store semantics across several pointer registers. Risks/study notes: expectations rely on little-endian word assembly and on only the low 16 bits of each source register being stored; `DATA_ADDR_4`/`DATA_ADDR_7` are present but unused here.
