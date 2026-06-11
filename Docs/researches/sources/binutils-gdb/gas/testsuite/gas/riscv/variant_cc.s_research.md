# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/variant_cc.s`
Purpose: minimal `.variant_cc` smoke test. It marks `foo` and `func`, then has `func` call `foo`, exercising attribute emission on both undefined and defined symbols. Risk is symbol-table annotation omissions.
