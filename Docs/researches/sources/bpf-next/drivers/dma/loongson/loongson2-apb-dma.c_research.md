# Research: sources/bpf-next/drivers/dma/loongson/loongson2-apb-dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/loongson/loongson2-apb-dma.c`
- Purpose: Loongson-2 single-channel APB DMA driver using chained hardware descriptors for slave SG and cyclic transfers.
- Important symbols/configuration: controller command bits in `LDMA_ORDER_ERG`; hardware descriptor `ls2x_dma_hw_desc`; software descriptor `ls2x_dma_desc`; transfer path `ls2x_dma_start_transfer`, `ls2x_dma_fill_desc`, `ls2x_dma_prep_*`; pause/resume via global command writes.
- Dependencies/integration/risk/study notes: depends on clock, OF DMA controller registration, a single IRQ, DMA pools, and `virt-dma`; integrates one virtual channel onto one hardware engine; visible risks are the apparent typo `dmaenginem_async_device_register`, questionable validity check in `ls2x_dmac_detect_burst()`, and global start/stop writes that assume only one in-flight hardware context.
