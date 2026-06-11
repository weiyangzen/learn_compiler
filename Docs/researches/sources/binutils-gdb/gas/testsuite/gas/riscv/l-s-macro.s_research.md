# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/l-s-macro.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/l-s-macro.s`
Purpose: validates load/store macro forms that use symbols directly rather than explicit base+offset. Important configuration is RV64 gating for `lwu`; otherwise it covers `lb/lh/lw/ld` and matching stores to `bval/hval/wval/dval`. Integration role is macro expansion and relocation selection; risk is wrong access width or symbol-address lowering.
