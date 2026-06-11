# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.c`
- Core BO implementation on top of TTM: creation, placement selection, pin/vmap helpers, atomic page mapping, surface-ID validation, and eviction helpers.
- Important symbols: `qxl_bo_create()`, `qxl_ttm_placement_from_domain()`, `qxl_bo_vmap_locked()`, `qxl_bo_kmap_atomic_page()`, `qxl_bo_check_id()`, `qxl_surf_evict()/qxl_vram_evict()`.
- Dependencies: TTM object APIs, io-mapping fast paths, GEM object funcs, and surface allocation helpers from `qxl_cmd.c`.
- Integration role: storage/mapping substrate used by all command, image, release, and framebuffer paths.
- Risks/study notes: atomic page mapping falls back to full vmap for system-memory objects; move notifications evict surfaces when leaving `TTM_PL_PRIV`; object destruction again triggers `qxl_surface_evict()`, so surface lifecycle is defended in multiple layers.
