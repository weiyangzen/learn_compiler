# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_s1.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc_flagdreg_mvbrsft_s1.s`
Purpose: More complex hazard regression mixing `CC`, DSP MAC/ALU/shift, conditional moves, branches, and pointer-register writes. Key items: `INIT_P_REGS 0`, accumulator ops before and after `CC` production, and two major validation blocks. Integration role: deeper scheduler/dependency coverage than the base file. Risks/study notes: this is a good “integration” stress test for conditional execution.
