# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set6.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set6.S`
Assembler test for `R_RISCV_SET6`. It checks that the relocated word carries the low 6 bits of the referenced address.

The shifts differ by XLEN to keep only the least significant six bits. Integration role is niche relocation/toolchain validation, useful because short-field relocations are easy to mishandle.
