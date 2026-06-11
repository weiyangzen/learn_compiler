# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_resource.c`
- Purpose: core lifecycle, validation, eviction, dirtying, pinning, and lookup logic for vmwgfx resources.
- Important symbols: `vmw_resource_mob_attach/detach()` maintain an RB tree of resources attached to a guest-memory BO; `vmw_resource_validate()` drives create/bind/dirty-sync with LRU eviction fallback; `vmw_resource_unreserve()` requeues evictable resources onto per-type LRUs.
- Resource lifecycle: `vmw_resource_init()` sets baseline state; `vmw_resource_release()` handles unbind, dirty cleanup, binding-list destruction, guest-memory BO unref, hardware destroy, and id removal; `vmw_resource_alloc_id()` / `release_id()` wrap per-type `idr`s.
- Guest-memory integration: `vmw_resource_check_buffer()` allocates/reserves/validates backup BOs; `vmw_resource_do_evict()` unbinds/destroys hardware state and marks guest memory dirty; `vmw_resource_unbind_list()` bulk-unbinds all resources attached to a moving MOB.
- Query support: `vmw_query_readback_all()` and `vmw_query_move_notify()` ensure DX query state is read back before a query MOB leaves MOB memory.
- Risks/study notes: concurrency is layered across `resource_lock`, `cmdbuf_mutex`, `binding_mutex`, BO reservations, and ww tickets; several fields are booleans with non-boolean-looking assignments (`guest_memory_size = false/true`) worth auditing; `vmw_resource_evict_type()` declares a `ww_acquire_ctx ticket` without visible initialization before passing it downward.
