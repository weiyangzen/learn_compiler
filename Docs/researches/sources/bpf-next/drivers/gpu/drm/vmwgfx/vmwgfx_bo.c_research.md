# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_bo.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_bo.c`
- Purpose: vmwgfx-specific buffer-object lifecycle, placement, pinning, mapping, fencing, and user ioctl helpers on top of TTM/DRM GEM.
- Important symbols:
  - destruction and state teardown: `vmw_bo_free()`, `vmw_bo_swap_notify()`, `vmw_bo_move_notify()`.
  - placement/pinning: `vmw_bo_pin_in_placement()`, `vmw_bo_pin_in_vram_or_gmr()`, `vmw_bo_pin_in_vram()`, `vmw_bo_pin_in_start_of_vram()`, `vmw_bo_unpin()`, `vmw_bo_pin_reserved()`.
  - mapping: `vmw_bo_map_and_cache[_size]()`, `vmw_bo_unmap()`.
  - creation/init: internal `vmw_bo_init()`, public `vmw_bo_create()`.
  - user API: `vmw_user_bo_synccpu_ioctl()`, `vmw_bo_unref_ioctl()`, `vmw_user_bo_lookup()`.
  - placement construction: `set_placement_list()`, `vmw_bo_placement_set()`, `vmw_bo_placement_set_default_accelerated()`.
- Dependencies: TTM reservation/validation/kmap/fence APIs, vmwgfx resources/surfaces, DRM GEM, XArray for detached resources.
- Integration role: shared storage/memory-placement backbone for resources, contexts, command buffers, and imported/exported GEM objects.
- Risks:
  - many paths assume BO is pinned or reserved; comments and `dma_resv_assert_held()` enforce this informally.
  - `vmw_bo_map_and_cache_size()` increments `map_count` before checking existing map and relies on matching unmaps.
  - move/destroy paths intertwine BO lifetime with attached resources and dumb-surface backing semantics.
- Study notes: follow how vmwgfx overlays its own domains (`SYS`, `WAITABLE_SYS`, `VRAM`, `GMR`, `MOB`) onto TTM `ttm_place` arrays.
