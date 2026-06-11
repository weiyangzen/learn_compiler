# Research: sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.c

Source group: `group-001637-8db63a203b93`
Grouped report: `Docs/researches/groups/group-001637-8db63a203b93_research.md`

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.c`
- Purpose: core GEM/BO implementation for etnaviv: shmem and userptr backing, page pinning, sg-table management, mmap, CPU cache sync, IOMMU mapping bookkeeping, and object lifetime.
- Important symbols/configuration: page lifecycle `etnaviv_gem_get_pages()/put_pages()`, mmap/fault path `etnaviv_gem_mmap_offset()`, `etnaviv_gem_fault()`, VRAM mapping API `etnaviv_gem_mapping_get()/unreference()`, CPU sync `etnaviv_gem_cpu_prep()/fini()`, constructors `etnaviv_gem_new_handle()`, `etnaviv_gem_new_private()`, `etnaviv_gem_new_userptr()`, destructor `etnaviv_gem_free_object()`.
- Dependencies: DRM GEM/shmem/prime helpers, DMA API, reservation objects, IOMMU mapping layer, driver-private GEM object list.
- Integration role: this is the memory-management center for userspace-visible buffers and GPU address-space mappings.
- Risks: comments around `dma_unmap_sgtable()` highlight cache-line corruption hazards if CPU/device access overlaps incorrectly. `etnaviv_gem_prime_pin()` ignores the return value from `etnaviv_gem_get_pages()`, which may hide failures for non-imported BOs. Userptr BOs are non-mmapable and tied to `current->mm`.
- Study notes: mapping reuse and “reaped mapping” recovery in `etnaviv_gem_mapping_get()` are important for MMU behavior; cached vs WC vs uncached affects both mmap pgprot and CPU sync rules.
