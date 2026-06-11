# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_context.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_context.c`
- Purpose: creates, binds, unbinds, destroys, and exposes user contexts (legacy, guest-backed, DX), including binding-state tracking, cotables, and DX query MOB association.
- Important symbols:
  - `struct vmw_user_context`: combines `ttm_base_object`, `vmw_resource`, `vmw_ctx_binding_state`, `vmw_cmdbuf_res_manager`, cotables, and `dx_query_mob`.
  - resource functions: `vmw_legacy_context_func`, `vmw_gb_context_func`, `vmw_dx_context_func`.
  - creation/bind/unbind/destroy callbacks for GB and DX contexts.
  - user-object glue: `vmw_user_context_base_release()`, `vmw_context_define[_ioctl]()`, `vmw_extended_context_define_ioctl()`, `vmw_context_destroy_ioctl()`.
  - accessors: `vmw_context_binding_list()`, `vmw_context_res_man()`, `vmw_context_cotable()`, `vmw_context_binding_state()`, `vmw_context_bind_dx_query()`, `vmw_context_get_dx_query_mob()`.
  - helper scrubbing: `vmw_dx_context_scrub_cotables()`.
- Dependencies: TTM base-object layer, binding manager, BO layer, resource-private API, cotable allocation, query helpers, SVGA context commands.
- Integration role: main bridge between user-visible context handles and the internal `vmw_resource`/binding/cotable infrastructure.
- Risks:
  - destroy/unbind paths require careful lock ordering with `cmdbuf_mutex`, `binding_mutex`, and resource reservation.
  - DX query MOB is a non-refcounted backpointer on the BO side plus a refcounted pointer on the context side; both must stay synchronized.
  - legacy and guest-backed contexts diverge significantly; callers must respect `has_mob`/capability gates.
- Study notes: the user handle (`ttm_base_object`) is separate from the hardware/resource lifetime (`vmw_resource`); base-object release merely drops the resource ref.
