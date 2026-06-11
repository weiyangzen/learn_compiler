# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-fmemidx-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-fmemidx-fail.s`
Purpose: negative validator test for T-Head indexed FP memory instructions. It checks wrong destination type and index-scale immediates outside the valid `0..3` domain. Integration role is vendor FP addressing validation; risk is easy to miss because the instruction family is niche.
