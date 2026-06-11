# Research: sources/bpf-next/drivers/dma/hsu/hsu.h

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hsu/hsu.h`
Hardware register definitions and core data structures for the HSU DMA driver. Key items are the channel register offsets/bitfields, `struct hsu_dma_desc` with per-SG bookkeeping and DMA status, `struct hsu_dma_chan` carrying `virt_dma_chan`, config, and active descriptor, plus lightweight MMIO accessors. Integration role is to bridge generic DMA/virt-dma code with the HSU hardware programming model used by `hsu.c` and `pci.c`. Study note: the hardware only exposes four descriptor slots (`HSU_DMA_CHAN_NR_DESC`), so multi-SG transfers are chunked by repeated restarts.
