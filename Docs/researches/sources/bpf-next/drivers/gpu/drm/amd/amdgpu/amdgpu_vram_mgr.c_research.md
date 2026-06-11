# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c`
- Purpose: TTM VRAM resource manager built on `drm_buddy`/`gpu_buddy`, plus sysfs reporting and VRAM export helpers.
- Important symbols/config: sysfs attributes report total/visible/used/vendor VRAM; `amdgpu_vram_mgr_new()/del()` allocate/free VRAM blocks with placement flags like contiguous/topdown/cleared; `amdgpu_vram_mgr_reserve_range()` and reservation lists support fixed VRAM reservations; `amdgpu_vram_mgr_alloc_sgt()/free_sgt()` export VRAM as DMA-mapped scatter-gather tables; `amdgpu_vram_mgr_vis_usage()` tracks CPU-visible usage.
- Dependencies: TTM resource manager APIs, DRM buddy allocator, DMA mapping, `amdgpu_res_cursor`, GMC visible-VRAM sizing, and device cgroup region registration.
- Integration role: this is the allocator behind VRAM-backed BO placement. It also exposes bookkeeping for debugging/sysfs and provides task attribution for allocated VRAM blocks.
- Risks: allocation policy has many knobs (`CONTIGUOUS`, DCC alignment trim, topdown, restricted ranges), so placement bugs can be policy-dependent; `fini()` returns early if eviction fails, leaving manager state intact; visible-usage accounting depends on block-list consistency.
- Study notes: focus on `amdgpu_vram_mgr_new()` first. It shows how BO flags translate into buddy-allocation flags and how contiguous/DCC-special cases are handled.
