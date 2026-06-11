# Research: sources/bpf-next/tools/virtio/linux/dma-mapping.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/dma-mapping.h`
Userspace DMA API emulation that maps “DMA” to host virtual/physical identities and `kmalloc()` memory. Important symbols are `dma_alloc_coherent`, `dma_map_single`, `dma_map_page`, and the no-op unmap/sync helpers; it explicitly rejects `CONFIG_HAS_DMA`. Study note: this is compile/test scaffolding, not real DMA behavior.
