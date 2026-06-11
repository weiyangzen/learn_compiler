# Research: sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma.h

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ae4dma/ae4dma.h`
- Purpose: shared AE4 register map, descriptor layout, queue/device structs, and exported hooks; key definitions include `MAX_AE4_HW_QUEUES`, `struct ae4_cmd_queue`, `struct ae4dma_desc`, and `AE4_DMA_VERSION`.
- Dependencies/integration: directly includes PTDMA common headers plus `virt-dma`, making the layering explicit: AE4 is a PTDMA-flavored engine with different MMIO/descriptor semantics. Risks/study notes: field naming for AE4 descriptor address halves is non-obvious, and the queue structure mixes hardware-ring state with Linux synchronization primitives, so ownership/lifetime needs careful tracking.
