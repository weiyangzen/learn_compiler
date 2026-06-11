# Research: sources/binutils-gdb/sim/testsuite/pru/mul.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/pru/mul.s`
Purpose: covers PRU multiply and multiply-accumulate behavior, including pipeline timing and 64-bit results fetched through `xin`. Important configuration is implicit in special-register/I/O use: `r28`/`r29` are operands, `xin/xout 0,...` interact with the multiplier/MAC unit, and `qbne32` from [`testutils.inc`](sources/binutils-gdb/sim/testsuite/pru/testutils.inc) checks 32-bit halves. Risk/study: this is as much a timing/pipeline test as an arithmetic test, so it is valuable when inspecting simulator staging bugs.
