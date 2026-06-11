# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/tprel-add.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/tprel-add.s`
Purpose: negative/positive parser test for `%tprel_add`: it should be rejected in `amoadd.w` but required/accepted in four-operand `add`. Important symbols are TLS object `i` in `.tbss`. Integration role is relocation-operator placement rules; risk is allowing TLS relocations in illegal instruction templates.
