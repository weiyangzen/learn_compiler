# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub64.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub64.S`
Tests `R_RISCV_ADD64` / `R_RISCV_SUB64`. It loads a 64-bit relocated value on 64-bit, or just the low word on 32-bit, subtracts 32, and expects zero.

Integration role is 64-bit difference relocation coverage, relevant for module linker correctness across XLENs.
