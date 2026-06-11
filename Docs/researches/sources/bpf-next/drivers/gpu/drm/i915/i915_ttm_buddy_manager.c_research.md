# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.c

Source group: `group-001692-993f699486fe`
Grouped report: `Docs/researches/groups/group-001692-993f699486fe_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_ttm_buddy_manager.c`
- Purpose: TTM resource-manager backend built on `gpu_buddy` for i915 memory regions, with visible-memory accounting.
- Important symbols/config: private `struct i915_ttm_buddy_manager`, allocator/free hooks `i915_ttm_buddy_man_alloc/free`, placement checks `..._intersects/..._compatible`, debug dump, init/fini/reserve/avail helpers.
- Dependencies/integration: plugs into TTM via `ttm_resource_manager_func`, wraps `gpu_buddy`, and produces `i915_ttm_buddy_resource` allocations used by i915 memory management.
- Risks: visible BAR accounting is separate from buddy allocator availability and must stay balanced across alloc/free/reserve. Placement semantics depend on `lpfn/fpfn`, topdown/contiguous flags, and per-BO page alignment.
- Study notes: this file is the allocator policy layer; actual SG conversion for these resources is in `i915_scatterlist.c`.
