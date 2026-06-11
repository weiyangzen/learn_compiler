# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr_types.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr_types.h`
- Purpose: type definitions for Xe’s VRAM TTM manager and per-resource state.
- Important symbols: `struct xe_ttm_vram_mgr` stores the base `ttm_resource_manager`, `gpu_buddy`, visible-size bookkeeping, default page size, mutex, and memory type; `struct xe_ttm_vram_mgr_resource` stores the base resource, block list, visible-byte usage, and buddy flags.
- Dependencies/integration: these layouts are assumed by the container-of helpers and allocator/free logic in `xe_ttm_vram_mgr.c` and the stolen manager.
- Risks/study notes: `visible_size` comment says “Proped” and appears to mean “probed”; more importantly, visible-byte accounting is semantic state, not derivable from TTM alone.
