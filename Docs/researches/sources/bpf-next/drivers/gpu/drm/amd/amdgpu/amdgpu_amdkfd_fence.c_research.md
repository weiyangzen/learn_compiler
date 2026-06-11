# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_fence.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_fence.c`
- Purpose: implements `dma_fence` subclassing for KFD BO eviction and SVM eviction coordination.
- Important symbols/configuration: `amdgpu_amdkfd_fence_create`, `to_amdgpu_amdkfd_fence`, `amdkfd_fence_enable_signaling`, `amdkfd_fence_release`, `amdkfd_fence_check_mm`, `amdkfd_fence_ops`, and global `fence_seq`.
- Dependencies/integration: ties TTM/AMDGPU eviction to either `kgd2kfd_schedule_evict_and_restore_process` or `svm_range_schedule_evict_svm_bo`; stores `mm_struct` references and per-process `context_id`.
- Risks/study notes: fence meaning depends on `svm_bo == NULL` vs non-NULL; eviction-prevention only applies to non-SVM fences from the same `mm`; the release comment mentions unconditional signaling, but the visible implementation only drops the `mm` ref and frees via RCU.
