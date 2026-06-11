# Research: sources/bpf-next/arch/csky/mm/Makefile

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/mm/Makefile`
Build manifest for arch MM. It selects cache implementation by `CONFIG_CPU_HAS_CACHEV2`, always builds DMA/fault/init/ioremap/syscache/tlb/asid/context, and conditionally builds highmem and TCM. This file is a concise map of C-SKY MM feature coverage.
