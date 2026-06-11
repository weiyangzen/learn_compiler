# Research: sources/bpf-next/arch/riscv/kernel/vdso/vdso.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/vdso.S`
Embeds the built VDSO ELF image into the kernel binary by `incbin` between `vdso_start` and `vdso_end`, page-aligned. The path can be overridden via `__VDSO_PATH`.

Integration role is the bridge from the VDSO build artifact to the runtime mapper in `vdso.c`.
