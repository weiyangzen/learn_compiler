# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bb-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bb-fail.s`
Purpose: negative validator test for T-Head bit-manip instructions `th.srri`, `th.srriw`, `th.ext`, and `th.extu`. It covers out-of-range shift counts and malformed bit-range arguments. Risk is custom width rules being misapplied between full-width and word forms.
