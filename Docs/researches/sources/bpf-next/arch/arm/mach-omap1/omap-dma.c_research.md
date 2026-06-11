# Research: sources/bpf-next/arch/arm/mach-omap1/omap-dma.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/omap-dma.c`
Purpose: large legacy OMAP system DMA driver plus exported platform DMA API for OMAP1/OMAP2-style clients. Important symbols: global platform callbacks `p`/`d`, channel state `dma_chan[]`, request/start/stop/free APIs, IRQ handler `omap1_dma_irq_handler()`, platform-driver probe/remove, cmdline `omap_dma_reserve_ch=`. Dependencies/integration: depends heavily on `struct omap_system_dma_plat_info`, SoC-specific register ops, legacy drivers using direct DMA API, and variant errata flags. Risks/study notes: this file mixes generic platform-driver setup with many OMAP1-specific behaviors and compile-guarded client APIs; linked-channel logic, 1510 compatibility mode, and errata workarounds make control flow subtle. Memory barriers around start/stop are important for DMA visibility semantics.
