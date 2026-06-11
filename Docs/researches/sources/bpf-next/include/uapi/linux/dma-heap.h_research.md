# Research: sources/bpf-next/include/uapi/linux/dma-heap.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dma-heap.h`
- Minimal dmabuf-heap allocation UAPI: `struct dma_heap_allocation_data` carries allocation length, returned fd, fd flags, and heap flags for `DMA_HEAP_IOCTL_ALLOC`; validation masks are `DMA_HEAP_VALID_FD_FLAGS` and `DMA_HEAP_VALID_HEAP_FLAGS`.
- Integration role is allocator-side creation of DMA-BUF fds, complementary to `dma-buf.h`; the main risk is flag validation and the fact that the UAPI is intentionally narrow, so heap-specific behavior must be discovered elsewhere.
