# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bs-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/x-thead-bs-fail.s`
Purpose: negative test for `th.tst` immediate bounds. It checks `-1` and `64`, indicating a valid bit index range likely within `0..63`. Risk is unsigned-index validation drift.
