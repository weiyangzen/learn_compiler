# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.c

Source group: `group-001768-53872ce190d6`
Grouped report: `Docs/researches/groups/group-001768-53872ce190d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_gem.c`
- Purpose: Panthor GEM/shmem object implementation, kernel-only BO helpers, PRIME interop, BO labeling, cache-sync IOCTL backend, and debugfs BO accounting.
- Important symbols: `panthor_gem_init()` optionally enables a hugepage-backed GEM mount; `should_map_wc()` picks WC vs cached CPU mappings based on coherence and BO flags; `panthor_kernel_bo_create/destroy()` create GEMs mapped into a specific VM and labeled for kernel use; custom dma-buf ops add begin/end CPU access sync; `panthor_gem_sync()` performs per-range CPU cache maintenance for non-imported cached BOs.
- Dependencies/integration: tightly coupled to `panthor_vm`, FW memory allocation, GEM shmem helpers, dma-buf, and the `panthor_transparent_hugepage` module parameter.
- Risks/study notes: coherence handling is subtle and documented inline, especially for zeroed shmem pages and uncached mappings; exclusive-VM GEMs cannot be PRIME-exported; kernel BO destruction assumes the BO’s reservation object matches the VM root GEM contract.
