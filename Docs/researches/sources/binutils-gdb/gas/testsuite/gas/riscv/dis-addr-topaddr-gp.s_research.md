# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr-gp.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-addr-topaddr-gp.s`
Purpose: top-of-address-space GP-relative disassembly case. It sets `__global_pointer$` to the highest address and emits loads using positive and negative offsets so the disassembler must resolve wrap-sensitive absolute addresses correctly. Risk centers on signed offset handling when base is already maximal.
