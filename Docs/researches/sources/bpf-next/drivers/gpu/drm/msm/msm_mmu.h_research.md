# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_mmu.h

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_mmu.h`
- Purpose: shared MMU abstraction for MSM render/display address spaces.
- Important symbols: `struct msm_mmu_funcs` defines detach, prealloc, map/unmap, destroy, and stall-control hooks; `struct msm_mmu_prealloc` tracks reserved page-table pages for async VM updates; `struct msm_mmu` stores the backend vtable, fault handler callback, type, and currently active prealloc pool.
- Types: `enum msm_mmu_type` distinguishes legacy GPUMMU, generic IOMMU, and per-process IOMMU pagetable objects.
- Integration role: consumed by VM code (`msm_gem_vma.c`), GPU setup, KMS display VM setup, and the IOMMU backend implementation.
- Study notes: `msm_mmu->prealloc` is transient state, meant to be valid only while a VM_BIND job executes under `mmu_lock`.
