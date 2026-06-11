# Research: sources/bpf-next/sound/soc/fsl/fsl_dma.h

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_dma.h`
- Purpose: low-level hardware header for the Freescale Elo DMA controller, defining register layout, mode/status bits, address helpers, and descriptor structures.
- Important symbols: `struct ccsr_dma` / `ccsr_dma_channel`; mode bits like `CCSR_DMA_MR_EOSIE`, `CCSR_DMA_MR_EMP_EN`, `CCSR_DMA_MR_DAHTS_*`; status bits like `CCSR_DMA_SR_EOSI`; address helpers `CCSR_DMA_ECLNDAR_ADDR`, `CCSR_DMA_CLNDAR_ADDR`; descriptor structs `fsl_dma_list_descriptor` and `fsl_dma_link_descriptor`.
- Dependencies: endian integer types and `ilog2()` consumers in `fsl_dma.c`.
- Integration role: ABI-like MMIO and descriptor definition for the legacy DMA backend. The packed/aligned descriptor layout is binary-significant for hardware chaining.
- Risks: this is hardware-facing binary layout code, so alignment/packing and endianness are critical; callers must understand 36-bit address handling through upper bits in attribute/extended-address registers.
- Study notes: if auditing DMA behavior, this header is the map from software fields to controller-visible descriptor memory.
