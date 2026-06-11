# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_preempt_mgr.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_preempt_mgr.c`
- Purpose: implements a simple TTM resource manager for preemptible memory and exposes usage through sysfs.
- Important symbols: `amdgpu_preempt_mgr_new()` allocates a dummy `ttm_resource` with `start = AMDGPU_BO_INVALID_OFFSET`; `amdgpu_preempt_mgr_init()/fini()` register/unregister manager `AMDGPU_PL_PREEMPT`; `mem_info_preempt_used_show()` reports current usage.
- Configuration: manager size is initialized to `1 << 30`; `use_tt = true`; no real address-space allocation is performed, only usage accounting.
- Dependencies: TTM resource-manager API, device sysfs, `adev->mman.preempt_mgr`.
- Integration role: supports BOs created with `AMDGPU_GEM_CREATE_PREEMPTIBLE`, letting the driver account for this special pool separately from normal GTT/VRAM.
- Risks: because allocation is effectively unbounded except by configured manager size/accounting, correctness depends on higher-level policy rather than real address assignment. `fini()` bails out if eviction fails, leaving cleanup incomplete.
- Study notes: this is intentionally not a normal address allocator; read it as a quota/accounting manager.
