# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub32.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub32.S`
Equivalent test for `R_RISCV_ADD32` / `R_RISCV_SUB32`. It expects the relocated word to encode the 32-byte distance between `second` and `first`.

This covers full-word difference relocations in modules.
