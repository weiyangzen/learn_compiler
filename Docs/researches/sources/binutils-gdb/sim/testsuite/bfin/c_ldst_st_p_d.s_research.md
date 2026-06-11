# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d.s

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldst_st_p_d.s`
Purpose: fixed-address 32-bit stores from D regs into memory, then rereads as words. Dependencies are `imm32`, `loadsym`, and the local data buffers; integration role is the baseline D→memory store-path regression, with low risk except that only aligned fullword stores are exercised.
