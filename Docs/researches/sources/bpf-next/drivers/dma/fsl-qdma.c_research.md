# Research: sources/bpf-next/drivers/dma/fsl-qdma.c

Source group: `group-001262-112a1d02e287`
Grouped report: `Docs/researches/groups/group-001262-112a1d02e287_research.md`

## `sources/bpf-next/drivers/dma/fsl-qdma.c`
- Purpose: dmaengine memcpy driver for NXP Layerscape qDMA using command/status queues, per-queue DMA pools, and queue IRQ completions.
- Important symbols: `struct fsl_qdma_format`, `struct fsl_qdma_queue`, `struct fsl_qdma_comp`, `fsl_qdma_reg_init()`, `fsl_qdma_prep_memcpy()`, `fsl_qdma_enqueue_desc()`, `fsl_qdma_queue_transfer_complete()`.
- Dependencies/integration: uses virt-dma, DT-provided queue topology (`dma-channels`, `fsl,dma-queues`, `queue-sizes`, `status-sizes`, block count/offset), and MMIO register programming for controller/block/status spaces. Channels are mapped onto queues round-robin.
- Risks/study notes: queue completion bookkeeping is subtle and uses per-CPU “previous status” state to suppress duplicate status entries. `fsl_qdma_queue_handler()` checks `if (id < 0 && id > fsl_qdma->block_number)`, which can never be true; that looks like a latent bounds-check bug. The driver only advertises memcpy, despite having OF integration expectations in remove.
