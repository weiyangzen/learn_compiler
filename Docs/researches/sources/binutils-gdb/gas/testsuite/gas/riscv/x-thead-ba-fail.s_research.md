# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-ba-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-ba-fail.s`
Purpose: negative test for T-Head `th.addsl` shift-immediate bounds. Only `-1` and `4` are used, implying the legal range is small and closed. Risk is off-by-one acceptance for vendor immediates.
