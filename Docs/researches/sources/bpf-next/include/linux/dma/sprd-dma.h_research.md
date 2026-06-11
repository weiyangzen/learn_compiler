# Research: sources/bpf-next/include/linux/dma/sprd-dma.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/sprd-dma.h`
Purpose: configuration schema for Spreadtrum DMA, especially its two-stage transfer and linked-list modes.

Important symbols: flag-packing macros (`SPRD_DMA_FLAGS` and shifts), enums for channel mode, trigger mode, request mode, and interrupt type, plus `struct sprd_dma_linklist`. Dependencies are basic types and `phys_addr_t`.

Integration role: clients describe complex controller behavior such as source/destination staged channels, hardware-triggered chained execution, request granularity, interrupt selection, and linked-list memory layout. Risks: this header packs a lot of hardware meaning into bitfields and enums, and the long comments show that linked-list correctness depends on memory placement and circular pointer setup.

Study notes: the comments are unusually rich and effectively document the controller programming model; the link-list diagram is the most important study aid in the file.
