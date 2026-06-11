# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/lla32.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/lla32.s`
Purpose: positive test for `lla` materialization of absolute constants/symbol-like values on RV32. Important config is the set of `.set` values around 0, 0xfff/0x1000 boundaries, max positive, and 0xffffffff. Integration role is address-lowering and range handling; risk is off-by-one hi/lo splitting.
