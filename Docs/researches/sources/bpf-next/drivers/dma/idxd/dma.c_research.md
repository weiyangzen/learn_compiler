# Research: sources/bpf-next/drivers/dma/idxd/dma.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/dma.c`
DMAEngine front-end for IDXD kernel work queues. It allocates DMA channels per enabled WQ, prepares simple interrupt and memcpy descriptors (`DSA_OPCODE_NOOP`, `DSA_OPCODE_MEMMOVE`), submits immediately in `tx_submit`, and completes through `idxd_dma_complete_txd()` based on hardware completion records. Integration role is to bridge `idxd_desc`/portal submission infrastructure into the generic DMAEngine API once a WQ is bound to the `dmaengine` subdriver. Risks/study notes: `tx_status` reports `DMA_OUT_OF_ORDER` unconditionally, submission is fire-and-forget with no issue-pending queue, and completion/error semantics depend on device-specific completion status plus optional interrupt-handle resubmission.
