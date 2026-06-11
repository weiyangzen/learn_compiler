# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem.c`
- Purpose: main GEM object implementation: allocation, shmem backing pages, sg-table creation, LRU accounting, VM/IOMMU mappings, pin/unpin, vmap, purge/evict, mmap faults, import helpers, debug description, and kernel/internal allocation helpers.
- Important symbols: `struct msm_gem_object` accessors via `to_msm_bo()`, `msm_gem_new()/new_handle()`, `get_pages()/put_pages()`, `msm_gem_get_and_pin_iova*()`, `msm_gem_set_iova()`, `msm_gem_get/put_vaddr()`, `msm_gem_madvise()`, `msm_gem_purge()/evict()`, `msm_gem_fault()`, and `msm_gem_free_object()`.
- Dependencies: shmem-backed DRM GEM, `drm_gpuvm`, `drm_exec`, dma-resv locking, IOMMU/MMU helpers, LRU helpers, PRIME, and optional KMS VM state.
- Integration role: this is the memory-management core for both display and GPU paths. It mediates between userspace handles, kernel-managed or userspace-managed VMs, CPU mappings, and IOMMU mappings.
- Risks: lock discipline is complex and critical. The code mixes object locks, VM locks, LRU lock, dma-resv fences, and lazy VMA teardown via `vma_ref`. `MSM_BO_NO_SHARE` changes `obj->resv` ownership semantics, which is subtle but central. Purge/evict behavior differs for imported vs native buffers and for KMS vs per-process VMs.
- Study notes: the best reading order is allocation/LRU, then backing pages, then VMA/IOVA helpers, then CPU vmap/madvise, then free/import/export interactions. The comments around `vma_ref`, `msm_gem_assert_locked()`, and VM teardown are unusually informative.
