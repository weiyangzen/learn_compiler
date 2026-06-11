# Research: sources/bpf-next/drivers/dma/bcm2835-dma.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bcm2835-dma.c`
- Purpose: BCM2835 DMA controller driver using the `virt-dma` framework for memcpy, slave SG, and cyclic audio-style transfers.
- Key symbols/config: `struct bcm2835_dmadev`, `bcm2835_chan`, and `bcm2835_desc` model a controller, one HW channel, and a control-block chain; `bcm2835_dma_create_cb_chain()` builds aligned DMA control blocks from a dma-pool, and `bcm2835_dma_create_cb_set_length()` handles lite-channel size caps and cyclic period boundaries.
- Dependencies/integration/risk: integrates with DT via `brcm,dma-channel-mask`, named IRQs or legacy IRQ layout, `of_dma_controller_register()`, and `virt-dma`; cyclic playback/record uses wrapped CB chains and special-case zero-page optimization for mem-to-dev silence; study the shared-IRQ interrupt filter, residue computation from live source/dest registers, and lite-vs-full channel constraints because those govern correctness under audio workloads.
