# Research: sources/bpf-next/arch/sh/include/asm/dma.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/dma.h`
- Purpose/key symbols: SH DMA API surface for DMAC drivers. Defines transfer mode bits (`DMA_MODE_{READ,WRITE}`, `DMA_AUTOINIT`), DMAC/channel capability flags, and the core data structures `dma_ops`, `dma_channel`, `dma_info`, `dma_chan_caps`.
- Dependencies/integration/risks: Pulls in kernel device, waitqueue, spinlock, and generic DMA headers; exported helpers tie this ABI to `arch/sh/drivers/dma/*` and sysfs setup. Main risk is that `mode`, `flags`, `caps`, and `dev_id` semantics are controller-specific, so misuse depends on board DMAC implementation rather than this header.
