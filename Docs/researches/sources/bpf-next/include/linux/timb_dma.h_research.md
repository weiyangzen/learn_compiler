# Research: sources/bpf-next/include/linux/timb_dma.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timb_dma.h`
- Purpose: platform-data schema for the Timberdale FPGA DMA engine.
- Important symbols: `struct timb_dma_platform_data_channel`, `struct timb_dma_platform_data`.
- Dependencies: uses `bool` and standard integer types.
- Integration role: board/platform code describes DMA channel directions and descriptor sizing to the DMA driver.
- Risks/study notes: channel array is fixed at 32 entries; correctness depends on platform data matching actual FPGA design, especially descriptor counts/elements.
