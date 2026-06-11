# Research: sources/bpf-next/arch/csky/include/asm/vdso.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/include/asm/vdso.h`
Defines `VDSO_SYMBOL(base, name)` to compute user-visible symbol addresses from the mapped vDSO base. It depends on linker-exported `__vdso_*` symbols and is used by signal setup to route `rt_sigreturn`. Study note: the macro relies on vDSO symbols being laid out at offset 0 in the ELF image.
