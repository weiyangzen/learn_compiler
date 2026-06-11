# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.c`
Purpose: implements AMDGPU’s fence-aggregation object for collecting, deduplicating, filtering, waiting on, and transferring synchronization dependencies across submissions. Important symbols are `struct amdgpu_sync_entry`, `amdgpu_sync_create`, `amdgpu_sync_fence`, `amdgpu_sync_resv`, `amdgpu_sync_kfd`, `amdgpu_sync_peek_fence/get_fence`, `amdgpu_sync_clone/move`, `amdgpu_sync_push_to_job`, `amdgpu_sync_wait`, and slab init/fini. Dependencies/integration: integrates with DMA fences, DRM scheduler fences, reservation objects, KFD fence types, and AMDGPU job submission; filtering is driven by `enum amdgpu_sync_mode` plus fence owner classification. Risks/study notes: dedup is by fence context and later-seq selection, signaled fences are opportunistically cleaned during many operations, and implicit sync rules intentionally skip some KFD/VM fences depending on job owner.
