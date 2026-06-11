# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub8.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub8.S`
Tests `R_RISCV_ADD8` / `R_RISCV_SUB8` using an 8-bit storage location. Like the other SUB tests, success means the relocated byte equals the 32-byte label distance.

Small-field relocation handling is the main study target here.
