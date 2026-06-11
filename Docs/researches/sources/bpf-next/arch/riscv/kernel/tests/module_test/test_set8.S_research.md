# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set8.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_set8.S`
Assembler test for `R_RISCV_SET8`, analogous to the SET6/SET16/SET32 tests but for the low 8 bits. It returns zero when the relocation matches the label address fragment.

This is another narrow module-linking ABI/toolchain check.
