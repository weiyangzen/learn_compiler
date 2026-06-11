# Research: sources/bpf-next/arch/hexagon/include/asm/vdso.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/vdso.h`
Purpose: Hexagon vDSO data layout. Key items: `struct hexagon_vdso` currently only contains `rt_signal_trampoline[2]`. Dependencies/integration: used by `kernel/vdso.c` and signal setup. Risks/study: very small ABI surface; signal code assumes the trampoline pointer is valid in `mm->context.vdso`.
