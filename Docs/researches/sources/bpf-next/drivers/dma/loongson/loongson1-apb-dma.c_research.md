# Research: sources/bpf-next/drivers/dma/loongson/loongson1-apb-dma.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/loongson/loongson1-apb-dma.c`
- Purpose: Loongson-1 APB DMA driver implementing slave SG and cyclic transfers with linked-list descriptors per channel.
- Important symbols/configuration: descriptor layout `ls1x_dma_lli`; software objects `ls1x_dma_desc`, `ls1x_dma_chan`, `ls1x_dma`; hardware operations `ls1x_dma_query/start/stop`; prep path `ls1x_dma_prep_lli`, `ls1x_dma_prep_slave_sg`, `ls1x_dma_prep_dma_cyclic`.
- Dependencies/integration/risk/study notes: depends on platform IRQs, DMA pools, OF DMA controller registration, and `virt-dma`; integrates per-channel IRQ handling with current-LLI query for pause/resume and residue; visible risks include the apparent typo `dmaenginem_async_device_register`, cyclic state stored on the channel rather than per descriptor, and error-path sensitivity around descriptor pool/allocation cleanup.
