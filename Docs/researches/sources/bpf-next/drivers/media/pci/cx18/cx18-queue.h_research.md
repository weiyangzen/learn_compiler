# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-queue.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-queue.h`
- Purpose: publishes the queue/MDL/buffer utility API and fast-path inline helpers for DMA sync, byte swapping, and FIFO/LIFO enqueue variants.
- Important symbols: `CX18_DMA_UNMAPPED`; `cx18_buf_sync_for_cpu()`/`cx18_buf_sync_for_device()`; `cx18_mdl_sync_for_device()` and `cx18_mdl_swap()` choose single-buffer fast paths vs multi-buffer helpers; `cx18_enqueue()` and `cx18_push()` wrap `_cx18_enqueue()` with FIFO/LIFO semantics.
- Dependencies: requires `struct cx18_stream`, `struct cx18_buffer`, `struct cx18_mdl`, and Linux list/DMA primitives from included driver headers.
- Integration role: central header used by stream/VBI code so buffer ownership changes and DMA cache maintenance stay consistent across call sites.
- Risks: the single-buffer special cases optimize common paths but duplicate semantics; any future MDL invariant change has to keep header inline logic and `.c` helpers aligned.
- Study notes: the singular-list fast paths explain why queue code often treats one-buffer MDLs as the default case.
