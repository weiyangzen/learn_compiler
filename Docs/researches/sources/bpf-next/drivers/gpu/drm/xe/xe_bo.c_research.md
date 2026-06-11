# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo.c`
- Purpose: core Xe buffer-object implementation on top of TTM/DRM GEM. It owns placement selection, migration/eviction, TTM `ttm_tt` lifecycle, mmap/fault handling, pin/unpin, dumb BO creation, GEM ioctls, and purge/decompress flows.
- Important symbols/configuration: `xe_mem_type_to_name`, placement templates (`sys_placement`, `tt_placement`, `purge_placement`), `struct xe_ttm_tt`, `xe_ttm_funcs`, `xe_gem_object_funcs`, `xe_gem_vm_ops`, `xe_gem_create_ioctl()`, `xe_bo_move()`, `xe_bo_move_notify()`, `xe_bo_migrate()`, `xe_bo_validate()`, purge state helpers (`xe_bo_set_purgeable_state()`, `xe_ttm_bo_purge()`), CPU fault path (`xe_bo_cpu_fault*()`), pinned suspend/resume helpers.
- Dependencies: heavy coupling to TTM/DRM (`ttm_bo_validate`, `ttm_pool_alloc`, `drm_gem_*`, `drm_gpuvm_*`, `dma_resv`, `dma-buf`), Xe migration/VM/PM/VRAM subsystems (`xe_migrate*`, `xe_vm_*`, `xe_pm_runtime_*`, `xe_ttm_stolen_*`, `xe_sriov_vf_ccs_*`, `xe_pxp_*`).
- Integration role: this is the central memory-management boundary between userspace GEM APIs, GPU VM bindings, shrinker/reclaim, suspend/resume preservation, imported/exported dma-bufs, and hardware-specific VRAM/system/stolen placements.
- Risks: many paths require the BO `dma_resv` lock and sometimes VM lock; state transitions mix async fences, PM-runtime references, and multi-hop TTM moves; purgeable/pinned/imported BOs have explicit rejection paths for mmap/fault/migration; correctness depends on flag combinations and memory-type distinctions.
- Study notes: track the lifetime in phases: creation/placement setup -> validation/move -> CPU/GPU access -> reclaim/purge -> suspend/resume -> destruction. The most critical logic lives in `xe_bo_move()`, `xe_bo_move_notify()`, `xe_bo_cpu_fault()`, and `xe_gem_create_ioctl()`.
