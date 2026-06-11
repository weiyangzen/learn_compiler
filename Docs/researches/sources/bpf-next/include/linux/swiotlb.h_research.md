# Research: sources/bpf-next/include/linux/swiotlb.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swiotlb.h`
- Purpose: software I/O TLB API for DMA bounce buffering, including global initialization, per-device pool lookup, sync/unmap helpers, and optional dynamic/restricted-pool support.
- Important symbols/config: pool geometry constants (`IO_TLB_SEGSIZE`, `IO_TLB_SHIFT`, default size), `io_tlb_pool`, `io_tlb_mem`, and mapping/sync functions. Behavior branches on `CONFIG_SWIOTLB`, `CONFIG_SWIOTLB_DYNAMIC`, `CONFIG_DMA_RESTRICTED_POOL`, and `CONFIG_DEBUG_FS`.
- Dependencies/integration: depends on DMA/device/page/scatterlist concepts. DMA backends and drivers use these helpers to bounce inaccessible memory and synchronize CPU/device views.
- Risks/study notes: `swiotlb_find_pool()` contains explicit ordering commentary; dynamic-pool correctness depends on memory barriers and `dev->dma_uses_io_tlb`. Many helpers silently no-op when an address is not in a bounce pool, so debugging incorrect DMA addresses may require checking that lookup path.
