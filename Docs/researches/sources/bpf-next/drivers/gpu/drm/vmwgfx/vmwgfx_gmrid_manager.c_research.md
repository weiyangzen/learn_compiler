# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gmrid_manager.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_gmrid_manager.c`
- Purpose: TTM resource-manager implementation for allocating/freeing GMR or MOB IDs and tracking guest graphics-memory page consumption.
- Important symbols/configuration: `struct vmwgfx_gmrid_man` extends `ttm_resource_manager` with an `ida`, page counters, a spinlock, and a `type` (`VMW_PL_GMR` or `VMW_PL_MOB`). `vmw_gmrid_man_get_node()` allocates a TTM resource, assigns an ID, and enforces/expands the soft page limit.
- Dependencies: TTM resource-manager API, `ida` allocator, device limits (`max_gmr_ids`, `max_gmr_pages`, `max_mob_pages`), and host logging via `vmw_host_printf()`.
- Integration role: this is the allocator behind BO placements in GMR/MOB memory. It plugs into the device TTM manager table via `ttm_set_driver_manager()` and is later consulted by BO validation/placement code.
- Risks: page limit is soft and may auto-expand up to half of RAM, which prioritizes guest survival over strict accounting; failure path after overcommit must unwind both `used_gmr_pages` and ID allocation; concurrency relies on `ida` plus a separate spinlock for page accounting.
- Study notes: focus on `vmw_gmrid_man_get_node()` for behavior, especially the overflow/auto-grow branch. Initialization is straightforward: `vmw_gmrid_man_init()` chooses per-type limits and registers the manager with TTM.
