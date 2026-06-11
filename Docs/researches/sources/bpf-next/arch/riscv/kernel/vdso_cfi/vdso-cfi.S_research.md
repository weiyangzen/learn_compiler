# Research: sources/bpf-next/arch/riscv/kernel/vdso_cfi/vdso-cfi.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso_cfi/vdso-cfi.S`
Defines `vdso_cfi_start`/`vdso_cfi_end` by reusing `../vdso/vdso.S` with different macros and `__VDSO_PATH`. It embeds `arch/riscv/kernel/vdso_cfi/vdso-cfi.so`.

Integration role is the kernel-resident image for the CFI VDSO selected in `vdso.c`.
