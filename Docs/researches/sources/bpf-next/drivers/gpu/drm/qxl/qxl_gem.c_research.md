# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_gem.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_gem.c`
- Thin GEM lifecycle layer on top of QXL BO/TTM objects.
- Important symbols: `qxl_gem_object_create()`, `qxl_gem_object_create_with_handle()`, `qxl_gem_object_free()`, `qxl_gem_init()/fini()`.
- Dependencies: BO creation/eviction helpers and the per-device GEM object list protected by `qdev->gem.mutex`.
- Integration role: creates DRM-visible handles/objects while delegating placement and storage to `qxl_object.c` and `qxl_ttm.c`.
- Risks/study notes: `qxl_gem_object_free()` always calls `qxl_surface_evict()` before `ttm_bo_fini()`, so surface teardown is coupled to final GEM release; `create_with_handle()` returns `-ENOMEM` for any creation failure, losing the original error code.
