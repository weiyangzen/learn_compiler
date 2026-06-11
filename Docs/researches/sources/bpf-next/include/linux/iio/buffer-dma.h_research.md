# Research: sources/bpf-next/include/linux/iio/buffer-dma.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/buffer-dma.h`
- Purpose: core DMA-backed IIO buffer queue API and data structures.
- Important symbols: `enum iio_block_state`, `struct iio_dma_buffer_block`, `struct iio_dma_buffer_queue_fileio`, `struct iio_dma_buffer_queue`, `struct iio_dma_buffer_ops`, and functions for completion, abort, enable/disable/read/write, queue init/release, and DMABUF attach/enqueue management.
- Dependencies/integration: depends on IIO buffer internals, DMA-BUF attachments/fences, SG tables, kref, list/spinlock/mutex, and file-IO support.
- Risks: ownership and state transitions are central. Blocks move between incoming/active/outgoing/dead states under mixed mutex/spinlock protection; misuse can cause races or double-frees. DMABUF and cyclic-buffer paths add more lifetime complexity.
- Study notes: understand queue locking split: `lock` for configuration/file IO and `list_lock` for atomic-context list transitions.
