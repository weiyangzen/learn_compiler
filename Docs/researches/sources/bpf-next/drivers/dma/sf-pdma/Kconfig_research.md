# Research: sources/bpf-next/drivers/dma/sf-pdma/Kconfig

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/sf-pdma/Kconfig`
- Purpose: build-time option for SiFive PDMA support.
- Important symbols/configuration: `CONFIG_SF_PDMA` is tristate, depends on `HAS_IOMEM`, and selects `DMA_ENGINE` plus `DMA_VIRTUAL_CHANNELS`.
- Dependencies: controls compilation of `sf-pdma.o`.
- Integration role: enables the whole SiFive/Microchip PDMA DMAEngine driver.
- Risks: no platform-specific dependency beyond MMIO, so COMPILE_TEST-style builds may include it broadly.
- Study notes: help text is minimal; capabilities are clearer in the C sources.
