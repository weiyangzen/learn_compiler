# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c`
- Purpose: TTM resource manager for GTT/GART space, plus simple GTT usage sysfs reporting.
- Important symbols/configuration: `GART_ENTRY_WITHOUT_BO_COLOR`, sysfs attrs `mem_info_gtt_total`/`mem_info_gtt_used`, manager callbacks (`amdgpu_gtt_mgr_new/del/intersects/compatible/debug`), and helper APIs for non-BO GART allocations (`amdgpu_gtt_mgr_alloc_entries/free_entries/recover`).
- Dependencies: built on `ttm_range_manager`, `drm_mm`, and AMDGPU memory-manager state (`adev->mman.gtt_mgr`, `adev->gmc.gart_size`).
- Integration role: provides the address-space allocator for TTM TT resources and for special GART mappings that are not attached to a normal GTT BO.
- Risks: `amdgpu_gtt_mgr_new` only enforces global usage limits for non-temporary placements; entries without `lpfn` are created without immediate DRM MM insertion and rely on later handling; `amdgpu_gtt_mgr_fini` silently returns if eviction fails, leaving teardown incomplete.
- Study notes: the special “without BO color” path is important because it distinguishes ordinary TT BO mappings from ad hoc GART entries used elsewhere in the driver.
