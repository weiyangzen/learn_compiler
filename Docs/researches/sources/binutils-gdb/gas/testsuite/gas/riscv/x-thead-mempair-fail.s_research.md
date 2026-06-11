# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-mempair-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-mempair-fail.s`
Purpose: negative validator test for T-Head pair load/store instructions. It checks bad register classes/overlaps, out-of-range offset and alignment fields, and illegal base/destination aliasing. Risk is pair-instruction constraints being only partially enforced.
