# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_res_cursor.h

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_res_cursor.h`
Purpose: header-only cursor for walking fragmented TTM resources as contiguous address ranges, especially VRAM buddy allocations and range-manager-backed TT/doorbell/MMIO-remap allocations. Important symbols are `struct amdgpu_res_cursor`, `amdgpu_res_first`, `amdgpu_res_next`, and `amdgpu_res_cleared`; the implementation branches on `res->mem_type` and uses either `gpu_buddy_block` lists or `drm_mm_node` arrays. Dependencies/integration: ties TTM resource objects to AMDGPU VRAM manager metadata via `to_amdgpu_vram_mgr_resource`, `to_ttm_range_mgr_node`, and helper queries like `amdgpu_vram_mgr_block_start/size`. Risks/study notes: unsupported memory types fall back to a single flat span, `BUG_ON(start + size > res->size)` makes bounds correctness mandatory, and `amdgpu_res_cleared` only reports meaningful state for VRAM blocks.
