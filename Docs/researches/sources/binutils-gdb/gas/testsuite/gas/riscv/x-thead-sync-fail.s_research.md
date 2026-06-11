# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-sync-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-sync-fail.s`
Purpose: negative syntax test for T-Head sync/cache fence instructions. It gives missing operands to `th.sfence.vmas` and extra operands to zero-operand sync forms. Risk is operand-count leniency on fence-like vendor instructions.
