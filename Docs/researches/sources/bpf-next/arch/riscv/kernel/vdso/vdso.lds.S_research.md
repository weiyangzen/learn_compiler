# Research: sources/bpf-next/arch/riscv/kernel/vdso/vdso.lds.S

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/vdso.lds.S`
Linker script for the VDSO shared object. It lays out dynamic sections, rodata, notes, EH frames, text, and alternative sections, defines explicit program headers, and exports only intended `__vdso_*` symbols under version `LINUX_4.15`.

Key integration details are `VDSO_VVAR_SYMS`, optional `HAS_VGETTIMEOFDAY`, omission of compat-only hwprobe/getrandom exports, and the single `PT_LOAD` executable mapping. Risk is direct ABI impact: symbol-version or layout changes alter the userspace contract.
