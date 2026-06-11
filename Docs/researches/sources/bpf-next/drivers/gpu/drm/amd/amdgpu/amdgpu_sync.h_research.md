# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.h`
Purpose: declares the sync object, sync modes, and public fence-collection/manipulation APIs. Important symbols are `enum amdgpu_sync_mode`, `struct amdgpu_sync`, and the full set of helper prototypes from creation through cleanup. Integration role: this is the internal interface between command submission code and the fence-aggregation logic in `amdgpu_sync.c`. Study note: the hashtable is small (`DECLARE_HASHTABLE(fences, 4)`), so behavior depends more on context-based deduplication than on wide hashing.
