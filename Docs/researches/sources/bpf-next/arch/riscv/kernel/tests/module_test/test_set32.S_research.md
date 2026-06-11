# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set32.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set32.S`
Assembler test for `R_RISCV_SET32`. It loads the relocated word at `set32`, compares it against the low 32 bits of the label address, and returns zero if the linker populated the relocation correctly.

On 64-bit, it masks the computed address down via `slli/srli`. Integration role is the 32-bit relocation variant coverage.
