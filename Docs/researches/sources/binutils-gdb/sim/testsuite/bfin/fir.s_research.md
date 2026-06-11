# Research: sources/binutils-gdb/sim/testsuite/bfin/fir.s

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/fir.s`
Purpose: compute a direct FIR filter two outputs at a time using dual MACs and staggered data/coefficient loads. The key structure is the nested `LSETUP` loops over input and coefficient buffers, with `P0` advancing by two samples per outer iteration and `A1`/`A0` accumulating adjacent outputs in parallel. Integration role: realistic DSP kernel coverage; study note: the comments are important because the load/accumulate scheduling is intentionally nontrivial.
