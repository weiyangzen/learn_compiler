# Research: sources/bpf-next/include/trace/events/dma_buf.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/dma_buf.h`
- Purpose: tracepoints for DMA-BUF export/get/put/mmap, attachment/detachment, and fd creation/access.
- Important symbols/configuration: event classes `dma_buf`, `dma_buf_attach_dev`, and `dma_buf_fd` normalize around exporter name, buffer size, inode number, attachment pointer, device name, and fd. `dma_buf_fd` is conditionally emitted only for `fd >= 0`.
- Dependencies: `linux/dma-buf.h`, `linux/tracepoint.h`.
- Integration role: exposes DMA-BUF lifecycle and sharing edges between exporters and devices.
- Risks: identifiers are largely `exp_name` plus inode number; attachment identity is a raw pointer. The `dma_buf_fd` event name is the same as its event class base, which is legal but easy to misread.
- Study notes: the file cleanly separates core object lifecycle from attachment lifecycle and userspace-fd exposure.
