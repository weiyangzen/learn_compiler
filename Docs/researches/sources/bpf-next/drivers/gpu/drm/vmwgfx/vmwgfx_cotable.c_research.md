# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cotable.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cotable.c`
- Purpose: models DX context object tables (COTables) as resources with MOB backing so eviction/readback/scrub/rebind can reuse the generic resource framework.
- Important symbols:
  - `struct vmw_cotable`: resource wrapper holding owning context, readback size, highest seen entry, type, scrubbed flag, and a list of dependent resources.
  - static metadata: `co_info[]` (entry sizes, minimum initial entries, optional unbind callbacks) and `vmw_cotable_scrub_order[]`.
  - resource callbacks: `vmw_cotable_create()/bind()/unbind()/destroy()`, `vmw_hw_cotable_destroy()`.
  - scrub/rebind/readback/resize helpers: `vmw_cotable_scrub()`, `vmw_cotable_unscrub()`, `vmw_cotable_readback()`, `vmw_cotable_resize()`.
  - allocation and tracking: `vmw_cotable_alloc()`, `vmw_cotable_notify()`, `vmw_cotable_add_resource()`.
- Dependencies: BO API, command submission, resource-private API, context scrub helper, view/shader/stream-output cotable cleanup hooks, TTM validation/kmap/fencing.
- Integration role: per-DX-context state tables that must survive swapout by reading back into MOBs, be scrubbed before context unbind, and resize as larger object IDs appear.
- Risks:
  - `vmw_cotable_resize()` is delicate: once the device is switched to the new MOB, failure recovery is limited.
  - scrubbed state and `res->id = -1` are overloaded to force later recreate/unscrub on validate.
  - active-resource cleanup behavior varies by cotable type through `co_info[].unbind_func`.
- Study notes: the essential lifecycle is `notify seen entry -> maybe resize on next validate -> bind/unscrub when used -> scrub/readback on eviction/unbind`.
