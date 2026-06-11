# Research: sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/dmabuf-cache.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/dmabuf-cache.c`
DMA-buf mapping cache for Tegra VDE buffer reuse. It tracks attachment, sg-table, optional IOVA mapping, delayed unmap work, and a refcount in `struct tegra_vde_cache_entry`; key entry points are `tegra_vde_dmabuf_cache_map()`, `..._unmap()`, `..._unmap_sync()`, and `..._unmap_all()`. Dependencies include DMA-buf core, workqueues, IOVA/IOMMU helpers from `iommu.c`, and shared VDE state/locks from `vde.h`. Integration role: avoids repeated attach/map costs across decode operations and supports both direct DMA-address use and IOMMU-backed remapping. Risks/study notes: cache entries are keyed only by `dmabuf` pointer and not direction, so mixed read/write users are collapsed by upgrading direction to `DMA_BIDIRECTIONAL`; delayed unmap means teardown paths must call sync/all cleanup to avoid stale mappings.
