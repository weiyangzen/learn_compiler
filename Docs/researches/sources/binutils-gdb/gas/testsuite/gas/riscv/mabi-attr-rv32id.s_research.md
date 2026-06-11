# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32id.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/mabi-attr-rv32id.s`
Purpose: same pattern as the previous file but for `rv32ifd`, ensuring FP-capable arch attributes coexist with PIC codegen. Integration role is attribute propagation from assembly directives. Risk is stale attribute strings when ISA parsing evolves.
