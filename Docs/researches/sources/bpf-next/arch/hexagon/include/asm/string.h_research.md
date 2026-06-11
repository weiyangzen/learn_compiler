# Research: sources/bpf-next/arch/hexagon/include/asm/string.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/string.h`
Purpose: arch string/memory primitive declarations. Key items: advertises `__HAVE_ARCH_MEMCPY` and `__HAVE_ARCH_MEMSET`, declaring assembly `memcpy` and `memset` for kernel builds. Dependencies/integration: implemented in `arch/hexagon/lib`. Risks/study: no memmove; memset comment notes a future optimization path.
