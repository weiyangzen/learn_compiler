# Research: sources/bpf-next/arch/hexagon/kernel/Makefile

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/Makefile`
Purpose: Hexagon kernel object composition. Key items: always builds `vmlinux.lds`, common core objects, VM support objects, and conditional SMP/KGDB/module/DMA/stacktrace pieces. Integration: defines the architecture kernel build graph. Risks/study: VM-specific objects are mandatory, reinforcing that this port targets the Hexagon VM model.
