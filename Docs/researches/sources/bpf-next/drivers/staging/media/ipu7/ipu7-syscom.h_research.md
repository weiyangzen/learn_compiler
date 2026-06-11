# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-syscom.h`
- Purpose: public declarations for the syscom ring-buffer context and helper APIs.
- Important symbols: `struct syscom_queue_config` stores token array pointer, queue size, token size, and capacity; `struct ipu7_syscom_context` stores queue counts, config array, MMIO index base, and backing DMA memory.
- Integration role: shared transport descriptor between syscom users and `ipu7-syscom.c`.
- Study notes: `queue_mem_dma_addr` plus `queue_mem`/`queue_mem_size` show that queue descriptors and token storage are DMA-visible shared memory, while `queue_indices` is an MMIO doorbell/index area.
