# Research: sources/bpf-next/drivers/dma/stm32/Kconfig

Source group: `group-001271-7937b63265cc`
Grouped report: `Docs/researches/groups/group-001271-7937b63265cc_research.md`

## `sources/bpf-next/drivers/dma/stm32/Kconfig`
- Purpose: build-time configuration menu for STM32 DMA-family drivers.
- Important symbols: `STM32_DMA`, `STM32_DMAMUX`, `STM32_MDMA`, `STM32_DMA3`, with their dependency/select relationships.
- Dependencies: ties these drivers to `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `OF`, and STM32/COMPILE_TEST platform selection.
- Integration role: gates which STM32 DMA implementations and the DMAMUX router can be built into the kernel.
- Risks: `STM32_DMAMUX` depends specifically on `STM32_DMA`, so this file does not describe a DMAMUX-for-DMA3 path; `STM32_DMA3` is `tristate` while older STM32 DMA options are `bool`.
- Study notes: use this file to understand feature partitioning before reading code: legacy DMA, mux, MDMA, and DMA3 are separate drivers.
