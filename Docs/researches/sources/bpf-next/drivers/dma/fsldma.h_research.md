# Research: sources/bpf-next/drivers/dma/fsldma.h

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/fsldma.h`
Shared register map, bit definitions, descriptor layout, channel/device structs, and endianness conversion helpers for `fsldma.c`. Key ABI-relevant pieces are `struct fsl_dma_ld_hw` and `struct fsl_desc_sw`, both 32-byte aligned, plus `FSL_DMA_IN/OUT` and `CPU_TO_DMA`/`DMA_TO_CPU`, which abstract big- vs little-endian MMIO and descriptor encoding. Integration role is to define the software model (`fsldma_device`, `fsldma_chan`) and the controller feature bits (`FSL_DMA_IP_85XX`, `FSL_DMA_IP_83XX`, external pause/start flags). Study risk: several status bits alias numerically (`EOCDI`/`EOLSI`), and cross-arch 64-bit MMIO access semantics depend on these helpers being correct.
