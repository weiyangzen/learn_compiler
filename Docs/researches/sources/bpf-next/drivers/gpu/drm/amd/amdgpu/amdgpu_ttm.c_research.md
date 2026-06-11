# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c

Source group: `group-001330-8827ecde63c3`
Grouped report: `Docs/researches/groups/group-001330-8827ecde63c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c`
- Purpose: AMDGPU’s TTM backend implementation. It owns BO placement/eviction policy, GPU-assisted moves/fills, GART binding, userptr page handling, VRAM/GTT/on-chip memory manager init, reserved VRAM regions, and debugfs memory access paths.
- Important symbols: `amdgpu_evict_flags()` decides eviction destinations; `amdgpu_bo_move()` is the main move path; `amdgpu_move_blit()` and `amdgpu_ttm_copy_mem_to_mem()` use SDMA/buffer funcs plus temporary GART windows; `amdgpu_ttm_map_buffer()` synthesizes CPU-inaccessible access via GART mappings; `amdgpu_ttm_tt_{create,populate,unpopulate}` implement TTM TT lifecycle; `amdgpu_ttm_backend_{bind,unbind}` manage GART bindings; `amdgpu_ttm_tt_pde_flags()` / `...pte_flags()` define VM mapping attributes.
- Memory/configuration model: extends TTM with AMD-specific placements (`AMDGPU_PL_GDS/GWS/OA/PREEMPT/DOORBELL/MMIO_REMAP`), buffer-func enable/disable state, per-entity GART windows, VRAM reservation regions, and an MMIO-remap singleton BO. `amdgpu_bo_driver` wires these hooks into TTM.
- Dependencies: Linux DMA/SG/IOMMU/MM subsystems, DRM TTM core, AMDGPU BO/VM/GART/rings/schedulers, HMM for userptr, PSP/ATOM helpers for VRAM reservation sizing, and debugfs.
- Integration role: central bridge between generic TTM and AMDGPU hardware memory paths. Other driver code relies on it for BO migration, buffer clearing, page-table flags, imported dma-buf binding, firmware-reserved VRAM marking, reset-time GART rebinding, and debug tooling.
- Risks: many state-dependent fast/slow paths make correctness hinge on placement type, visibility, contiguity, and `buffer_funcs_enabled`; userptr/imported SG handling must pair map/unmap exactly; MMIO-remap/export code depends on callers validating I/O placement and peer DMA policy; fallback `ttm_bo_move_memcpy()` only works for CPU-visible/contiguous cases, so failed accel moves can still be terminal.
- Study notes: follow lifecycles in this order: TTM hook table -> BO move path -> GART bind/unbind -> TT populate/unpopulate -> device init/fini. The newer MMIO-remap path (`amdgpu_ttm_mmio_remap_alloc_sgt`, singleton MMIO_REMAP BO) is a notable non-page-backed export case.
