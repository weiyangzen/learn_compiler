# Research: sources/bpf-next/arch/arm/mach-rpc/dma.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rpc/dma.c`
Implements RiscPC/IOMD DMA engines and virtual DMA backends: scatter-gather progression for IOMD channels, FIQ-based floppy DMA handlers, ISA-style compatibility mapping, and DMA registration at `core_initcall`. Dependencies are IOMD registers, ISA DMA core, FIQ APIs, and page-boundary transfer rules; risks include subtle state-machine logic in `iomd_dma_handle()`, special cache-coherency hacks for non-SG users, and arch-specific FIQ handler setup.
