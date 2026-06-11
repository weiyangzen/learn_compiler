# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zbkb-64.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zbkb-64.s`
Purpose: RV64 companion for Zbkb, adding `rorw/rolw/roriw` and `packw` while omitting `zip/unzip`. Integration role is XLEN-specific subextension validation. Study note: direct comparison to the 32-bit file reveals which instructions are width-dependent.
