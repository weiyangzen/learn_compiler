# Research: sources/bpf-next/arch/arc/mm/Makefile

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/Makefile`
Purpose: build manifest for ARC MM sources. It always builds `extable.o ioremap.o dma.o fault.o init.o tlb.o tlbex.o cache.o mmap.o` and conditionally adds `highmem.o` under `CONFIG_HIGHMEM`. Integration role is simple object selection for the ARC memory-management subsystem. Study note: this file is the quickest map of the MM implementation surface covered by this subset.
