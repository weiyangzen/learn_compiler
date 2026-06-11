# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub6.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub6.S`
Tests `R_RISCV_SET6` combined with `R_RISCV_SUB6` over an 8-bit storage slot. It loads a byte, subtracts 32, and expects zero.

This is a narrower-field relocation case and therefore more toolchain-sensitive.
