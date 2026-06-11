# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_bo.h

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_bo.h`
- Purpose: public vmwgfx BO type and BO helper declarations.
- Important symbols:
  - `enum vmw_bo_domain` and `struct vmw_bo_params`: caller-facing placement and creation inputs.
  - `struct vmw_bo`: embeds `ttm_buffer_object`, placement arrays, cached kmap state, resource attachment tracking, CPU-writer/map counters, dumb-surface linkage.
  - exported operations for create/pin/unpin/map/fence/move/swap/user lookup.
  - inline priority helpers: `vmw_bo_prio_adjust()`, `vmw_bo_prio_add()`, `vmw_bo_prio_del()`.
  - ref helpers: `vmw_bo_reference()`, `vmw_bo_unreference()`, `vmw_user_bo_ref()/unref()`, `to_vmw_bo()`, `vmw_bo_mobid()`.
- Dependencies: TTM BO/placement, DRM GEM object layout, xarray/rbtree, SVGA guest pointer types.
- Integration role: central BO contract included by command submission, blit, context, and cotable code in this subset.
- Risks:
  - `dx_query_ctx` is explicitly non-refcounted and only protected by `binding_mutex`.
  - `res_prios` accounting drives eviction priority; mismatched add/del calls would skew BO priority.
- Study notes: the struct layout highlights two resource-attachment models: live `res_tree` entries and `detached_resources` stored in an xarray.
