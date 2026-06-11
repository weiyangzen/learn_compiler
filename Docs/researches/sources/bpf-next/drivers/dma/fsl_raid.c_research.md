# Research: sources/bpf-next/drivers/dma/fsl_raid.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl_raid.c`
- Purpose: dmaengine/async-tx offload driver for Freescale RAID Engine, supporting XOR, PQ, and memcpy by building hardware compound frames and command descriptor blocks per job ring.
- Important symbols: `fsl_re_prep_dma_xor()`, `fsl_re_prep_dma_pq()`, `fsl_re_prep_dma_memcpy()`, `fsl_re_issue_pending()`, `fsl_re_dequeue()`, `fsl_re_chan_probe()`, `fsl_re_probe()`.
- Dependencies/integration: integrates with Linux async_tx/dmaengine, DT child nodes for job queues/rings, DMA pools for compound-frame/CDB buffers and hardware ring memory, and big-endian MMIO registers. Hardware ordering is maintained through inbound/outbound job rings.
- Risks/study notes: error handling is intentionally minimal; comments state upper layers cannot recover cleanly. Completion matching scans active software descriptors against returned hardware descriptors by address. Some visible checks use pointer-vs-integer style (`if (desc <= 0)`), worth verifying. RAID6 continuation flags (`DMA_PREP_CONTINUE`, `DMA_PREP_PQ_DISABLE_P`) materially change descriptor construction.
