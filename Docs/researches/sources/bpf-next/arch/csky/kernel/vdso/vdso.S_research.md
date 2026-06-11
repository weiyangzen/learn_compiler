# Research: sources/bpf-next/arch/csky/kernel/vdso/vdso.S

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso/vdso.S`
Embeds `vdso.so` into the kernel image between page-aligned `vdso_start`/`vdso_end` symbols using `.incbin`. `vdso.c` later converts that region into a page list for mapping.
