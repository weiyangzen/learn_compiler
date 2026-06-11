# Research: sources/bpf-next/kernel/dma/Makefile

Source group: `group-003911-ee23bebce6b8`
Grouped report: `Docs/researches/groups/group-003911-ee23bebce6b8_research.md`

## `sources/bpf-next/kernel/dma/Makefile`
- Purpose: compile-time composition of DMA subsystem objects.
- Important symbols/configuration: `mapping.o` and `direct.o` come from `CONFIG_HAS_DMA`; `coherent.o`, `contiguous.o`, `debug.o`, `swiotlb.o`, `pool.o`, `remap.o`, and `map_benchmark.o` are independently gated by their feature configs.
- Dependencies/integration: links the Kconfig feature matrix to actual object inclusion.
- Study notes: useful for quickly identifying which source files can participate in a given kernel build and which code paths are generic versus optional.
