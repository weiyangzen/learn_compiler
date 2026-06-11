# Research: sources/bpf-next/drivers/scsi/elx/libefc/efclib.c

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efclib.c`
Purpose: top-level libefc initialization/destruction and global pending-frame cleanup.

Important symbols/configuration: `efcport_init()` initializes locks/lists and allocates the node mempool, node DMA pool, and ELS IO mempool. `efcport_destroy()` purges pending frames and destroys those pools.

Dependencies/integration: depends on `efc` object fields from `efclib.h`, kernel mempool/DMA APIs, and the backend `hw_seq_free` callback.

Risks/study notes: error unwinding is incomplete in the visible code: failure after node pool/DMA pool creation does not fully tear down earlier allocations in every branch. This file documents the intended locking model for libefc: broad serialization via `efc->lock`, outside the I/O fast path.
