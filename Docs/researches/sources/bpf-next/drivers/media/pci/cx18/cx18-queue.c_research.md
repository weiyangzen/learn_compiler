# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-queue.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-queue.c`
- Purpose: implements the cx18 stream buffer/MDL queue lifecycle, including allocation, free/idle/busy/full queue movement, DMA sync, firmware-facing MDL setup, and endian post-processing.
- Important symbols: `cx18_buf_swap()` swaps 32-bit words in-place; `cx18_queue_init()`, `_cx18_enqueue()`, and `cx18_dequeue()` maintain queue list/depth/`bytesused`; `cx18_queue_get_mdl()` matches a firmware-completed MDL by `id` in `q_busy` and recovers skipped MDLs; `cx18_load_queues()` programs `cx->scb->cpu_mdl[]`; `cx18_stream_alloc()` allocates MDLs, CPU buffers, and DMA mappings.
- Dependencies: uses Linux list/spinlock/atomic/DMA APIs, stream metadata from `struct cx18_stream`, SCB layout from `cx18-scb.h`, MMIO helpers from `cx18-io.h`, and stream type constants from `cx18-streams.h`.
- Integration role: this is the bridge between host memory management and encoder firmware transfer descriptors. `cx18_streams.c` starts capture, then these helpers populate SCB MDL entries and recycle descriptors as firmware completes them.
- Risks: `cx18_buf_swap()` assumes `bytesused` is 4-byte aligned; `cx18_queue_flush()` increments destination depth per moved MDL then reinitializes source queue wholesale, so correctness depends on caller serialization; `cx18_queue_get_mdl()` relies on single-threaded work-handler ordering rather than multi-queue locking; `cx18_load_queues()` deliberately lies about the last buffer length for partial MDLs, so firmware assumptions are part of the ABI.
- Study notes: trace the normal path `cx18_stream_alloc()` -> `cx18_load_queues()` -> `_cx18_stream_put_mdl_fw()` in `cx18-streams.c` -> firmware completion -> `cx18_queue_get_mdl()` -> consumer requeue/free.
