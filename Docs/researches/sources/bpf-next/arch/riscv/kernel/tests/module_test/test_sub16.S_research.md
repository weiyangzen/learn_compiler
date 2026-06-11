# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub16.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_sub16.S`
Assembler test for paired `R_RISCV_ADD16` / `R_RISCV_SUB16`. It defines `first` and `second` labels 32 bytes apart, emits both relocations against `sub16`, loads the resulting halfword, subtracts 32, and expects zero.

Integration role is validating linker support for computed-difference relocations in 16-bit fields. The same pattern recurs across other widths.
