# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_uleb128.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_uleb128.S`
Assembler test for `R_RISCV_SET_ULEB128` / `R_RISCV_SUB_ULEB128`, guarded by assembler capability. It validates both a small delta (`127`) and a larger delta (`0x07e8`) by subtracting the expected difference from relocated words and returning zero.

Integration role is toolchain feature coverage for ULEB128 relocation support. Risk is external: availability depends on assembler support, as probed in Kconfig.
