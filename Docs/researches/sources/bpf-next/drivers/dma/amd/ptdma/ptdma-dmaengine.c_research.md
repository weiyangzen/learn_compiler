# Research: sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dmaengine.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dmaengine.c`
- Purpose: shared DMAengine adapter for PTDMA and AE4; it allocates virt-dma descriptors, formats passthrough memcpy work, chooses the proper command queue, starts descriptors, handles callbacks/completion, and registers/unregisters the DMA device.
- Dependencies/integration: bridges `ptdma.h` and `ae4dma.h` into one DMAengine surface keyed by `pt->ver`; AE4 uses per-queue virt channels while legacy PTDMA uses one. Risks/study notes: the AE4 path relies on command-list order matching hardware ring retirement, `ae4_core_queue_full()` mixes `MAX_CMD_QLEN` (100) with hardware `CMD_Q_LEN` (32), and AE4 address packing writes upper bits into `src_lo/dst_lo` and lower bits into `src_hi/dst_hi`, so descriptor field semantics are a prime audit target.
