# Research: sources/bpf-next/drivers/iio/buffer/industrialio-buffer-dma.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/buffer/industrialio-buffer-dma.c`
Core generic DMA-buffer infrastructure for IIO, centered on block lifecycle management (`DONE`, `QUEUED`, `ACTIVE`, `DEAD`) and a queue abstraction that hardware-specific DMA drivers plug into through `iio_dma_buffer_ops`. Important symbols include `iio_dma_buffer_block_done()`, `iio_dma_buffer_request_update()`, `iio_dma_buffer_enable()/disable()`, DMABUF attach/enqueue helpers, and the fileio fallback path that allocates two coherent blocks. Integration role is foundational for high-rate buffered devices and DMAengine glue; main risks are concurrency complexity across mutex/spinlock/fence/workqueue boundaries, subtle reuse/dead-state rules, and reliance on drivers always calling `_block_done()` or abort helpers correctly.
