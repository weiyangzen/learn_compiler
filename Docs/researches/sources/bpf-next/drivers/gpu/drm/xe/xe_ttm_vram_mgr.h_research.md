# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_ttm_vram_mgr.h`
- Purpose: public API and inline cast helpers for the VRAM manager.
- Important symbols: init functions, SG allocation/free, usage queries, plus `to_xe_ttm_vram_mgr_resource()` and `to_xe_ttm_vram_mgr()`.
- Dependencies/integration: consumed by VRAM/stolen code and any path needing manager-specific resource inspection.
- Risks/study notes: inline container casts assume the exact embedding defined in `xe_ttm_vram_mgr_types.h`.
