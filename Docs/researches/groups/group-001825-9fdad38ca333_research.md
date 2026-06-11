## `sources/bpf-next/drivers/gpu/drm/vmwgfx/ttm_object.c`
- Purpose: implements vmwgfx’s TTM user-visible object layer: per-device handle allocation, per-file reference tracking, automatic cleanup on file close, and PRIME/dma-buf handle bridging.
- Important symbols:
  - `struct ttm_object_file`: per-open-file state with `ref_list`, `ref_hash`, `lock`, `refcount`.
  - `struct ttm_object_device`: per-device object namespace with `idr`, `object_lock`, wrapped `dma_buf_ops`.
  - `struct ttm_ref_object`: per-file reference node tying a `ttm_base_object` to a file.
  - `ttm_base_object_init()/unref()/lookup()/lookup_for_ref()`: base object lifetime and handle lookup.
  - `ttm_ref_object_add()/ttm_ref_object_base_unref()`: attach/detach file-owned refs.
  - PRIME path: `ttm_prime_object_init()`, `ttm_prime_handle_to_fd()`, `ttm_prime_fd_to_handle()`, `ttm_prime_dmabuf_release()`.
- Dependencies: Linux `idr`, `kref`, RCU, hash tables, `dma-buf`; vmwgfx-specific `vmwgfx_hash_item`, `VMWGFX_NUM_MOB`, `ttm_prime_object`.
- Integration role: foundational object-management layer used by higher vmwgfx user resources such as contexts; exports handles safely across file descriptors and ties object teardown to DRM file lifetime.
- Risks:
  - mixed locking/RCU lifecycle is subtle; `ttm_ref_object_release()` temporarily drops `tfile->lock`.
  - `ttm_prime_fd_to_handle()` returns `-ENOSYS` on foreign `dma_buf->ops`, and early-returns without `dma_buf_put()` in that branch as shown.
  - base-object freeing is delegated to caller release hooks; comments explicitly rely on `call_rcu()`/`kfree_rcu()` discipline.
- Study notes: follow the ownership chain `base object -> ref object -> file/device idr`; PRIME objects wrap a real object type by setting `base.object_type = ttm_prime_type` and preserving `real_type`.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/ttm_object.h`
- Purpose: public header for the TTM object/reference subsystem and PRIME-aware object wrapper.
- Important symbols:
  - `enum ttm_object_type`: generic plus driver-defined object type namespace.
  - `struct ttm_base_object`: user-visible base with `handle`, `tfile`, `refcount`, `refcount_release`, `shareable`.
  - `struct ttm_prime_object`: augments base with `mutex`, `size`, `real_type`, cached `dma_buf`.
  - APIs: base init/lookup/unref, ref add/unref, file/device init/release, PRIME fd/handle conversion.
  - helpers/macros: `ttm_base_object_kfree`, `ttm_prime_object_kfree`, `ttm_base_object_type()`, `ttm_bo_wait()`.
- Dependencies: Linux dma-buf/kref/list/RCU, TTM BO API, types from vmwgfx objects passed via callbacks.
- Integration role: ABI-facing contract for vmwgfx resource objects that need file-scoped handles and lifetime hooks; used by context code in this subset.
- Risks:
  - comments still mention older fields like `hash`/`ref_obj_release`; header and implementation should be read together.
  - callers must supply a correct `refcount_release()` that nulls the input pointer and eventually frees storage.
- Study notes: `ttm_base_object_type()` is the key helper when code wants the underlying type of a PRIME wrapper instead of `ttm_prime_type`.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmw_surface_cache.h`
- Purpose: inline math helpers for VMware surface layout, serialized sizes, mip geometry, and dirty-tracking location mapping.
- Important symbols:
  - format helpers: `vmw_surface_get_desc()`, `vmw_surface_is_*_screen_target_format()`.
  - sizing helpers: `vmw_surface_get_mip_size()`, `vmw_surface_get_image_buffer_size()`, `vmw_surface_get_serialized_size[_extended]()`, `vmw_surface_get_pixel_offset()`, `vmw_surface_get_image_offset()`.
  - cache structs: `vmw_surface_mip`, `vmw_surface_cache`, `vmw_surface_loc`.
  - dirty-tracking/layout helpers: `vmw_surface_setup_cache()`, `vmw_surface_get_loc()`, `vmw_surface_inc_loc()`, `vmw_surface_min_loc()/max_loc()`.
  - overflow handling: `clamped_umul32()` saturates to `U32_MAX`.
- Dependencies: `SVGA3dSurfaceDesc`, `g_SVGA3dSurfaceDescs`, `drm_vmw_size`, SVGA3D block/format definitions, kernel rounding macros.
- Integration role: pure header-only utility layer for surface serialization and backing-store dirty-region calculations; likely consumed by surface/resource code outside this excerpt.
- Risks:
  - `vmw_surface_get_serialized_size()` accumulates into `u32` without per-step saturation, unlike some helpers.
  - `vmw_surface_setup_cache()` rejects zero-derived row/image/sheet sizes via `-EINVAL`; malformed dimensions bubble up quickly.
  - planar vs non-planar paths differ materially; callers must use descriptor metadata correctly.
- Study notes: `vmw_surface_get_loc()` and `vmw_surface_inc_loc()` encode the backing-store-byte-offset to `(sheet, subresource, x/y/z)` mapping used for dirty tracking.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.c`
- Purpose: tracks context-to-resource bindings so they can be scrubbed when resources or contexts are swapped out, then rebound later.
- Important symbols:
  - `struct vmw_ctx_binding_state`: per-context state containing fixed storage for every bind slot, dirty bitmaps, and a scratch command buffer.
  - `struct vmw_binding_info` plus `vmw_binding_infos[]`: table-driven mapping from binding type to slot storage and scrub function.
  - state management: `vmw_binding_add()`, `vmw_binding_state_commit()`, `vmw_binding_state_kill()/scrub()/reset()`, `vmw_binding_res_list_kill()/scrub()`, `vmw_binding_rebind_all()`.
  - emit/scrub paths: per-binding scrubbers either emit immediate commands (`shader`, `texture`, `ib`, `so`) or mark dirty for batched emission (`sr`, `dx_rt`, `so_target`, `vb`, `uav`).
  - batching helpers: `vmw_collect_*`, `vmw_emit_set_sr/rt/so_target/vb/uav/cs_uav`, `vmw_binding_emit_dirty()`.
- Dependencies: `vmw_ctx_bindinfo*` types from `vmwgfx_binding.h`, SVGA3D command structs, `VMW_CMD_RESERVE/CTX_RESERVE`, context lookup via `vmw_context_binding_state()`, resource binding lists.
- Integration role: central safety layer between guest-backed contexts/resources and SVGA device validation; context and cotable code call into it before unbind/destroy.
- Risks:
  - state is globally serialized elsewhere (`binding_mutex` per file comments), but this file itself assumes callers obey that contract.
  - many operations depend on fixed array layout plus `offsetof`; `vmw_binding_build_asserts()` guards some assumptions only.
  - `vmw_binding_emit_dirty_ps()` breaks on error but still returns `0`, so failures in `vmw_emit_set_sr()` are effectively dropped in this excerpt.
- Study notes: understand the two phases: mutate in-memory binding slots, then emit scrub/rebind commands either immediately or through deferred dirty-bit flushes.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_binding.h`
- Purpose: declares binding types, per-binding metadata structs, and the binding-state management API.
- Important symbols:
  - `enum vmw_ctx_binding_type`: shader, RT, texture, CB, DX variants, UAVs, stream output, etc.
  - `struct vmw_ctx_bindinfo`: common node linking a binding into both the owning context list and the bound resource list.
  - derived metadata structs (`*_tex`, `*_shader`, `*_cb`, `*_view`, `*_so_target`, `*_vb`, `*_ib`, `*_uav`, `*_so`) carry command reconstruction data.
  - `struct vmw_dx_shader_bindings`: per-shader storage plus dirty tracking for SRVs.
  - API surface for add/commit/scrub/kill/rebind/allocation and `vmw_binding_dirtying()`.
- Dependencies: SVGA3D register definitions, `struct vmw_resource`, Linux list and bitmap macros.
- Integration role: shared contract between context code, resource code, and `vmwgfx_binding.c`; resource lists in `vmw_ctx_bindinfo` let one resource fan out to many contexts.
- Risks:
  - bindings hold non-refcounted `ctx`/`res` pointers by design; lifetime safety relies on external locking and destruction ordering.
  - `VMW_MAX_VIEW_BINDINGS` and array extents are ABI-relevant assumptions paired with build asserts in the C file.
- Study notes: the header shows which binding kinds are considered first-class by the manager; each struct only stores enough data to reconstruct hardware bind/unbind commands.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_blit.c`
- Purpose: CPU-side BO-to-BO blit helpers, including a diff-aware copy mode that computes a changed bounding rectangle.
- Important symbols:
  - diff scanners: macro-generated `vmw_find_first_diff_*()` / `vmw_find_last_diff_*()` and typed fast paths in `vmw_find_first_diff()` / `vmw_find_last_diff()`.
  - copy callbacks: `vmw_memcpy()` and `vmw_diff_memcpy()`.
  - page-wise blit path: `vmw_bo_cpu_blit_line()`, `vmw_bo_cpu_blit()`, `struct vmw_bo_blit_line_data`.
  - imported/external mapping path: `map_external()`, `unmap_external()`, `vmw_external_bo_copy()`.
- Dependencies: vmwgfx BO helpers, TTM page population, dma-buf vmap/vunmap, `drm_prime_sg_to_page_array()`, `kmap_atomic_prot()`, `vmw_diff_cpy`/`drm_rect` from other headers.
- Integration role: low-level copy path for guest memory/surface updates, with optional dirty-rectangle extraction for partial updates.
- Risks:
  - expects caller invariants such as `round_down(n, diff->cpp) == n`; otherwise it warns and skips copy.
  - `vmw_external_bo_copy()` ignores `diff->do_cpy` and marks the whole copied rectangle dirty, so diff precision is lost for external buffers.
  - page mapping/unmapping and SG fallback logic are sensitive to resource sizing and TTM population state.
- Study notes: the main optimization is “find first/last changed region, then copy only that span” per line; the rest of the file is about avoiding full-object vmaps.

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

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmd.c`
- Purpose: abstracts command submission over either legacy FIFO or command-buffer manager, plus capability probes and fence/query helpers.
- Important symbols:
  - capability checks: `vmw_supports_3d()`, `vmw_fifo_have_pitchlock()`, `vmw_cmd_supported()`.
  - FIFO lifecycle: `vmw_fifo_create()`, `vmw_fifo_destroy()`, `vmw_fifo_ping_host()`.
  - reservation/commit: `vmw_local_fifo_reserve()`, `vmw_local_fifo_commit()`, `vmw_cmd_ctx_reserve()`, `vmw_cmd_commit()`, `vmw_cmd_commit_flush()`, `vmw_cmd_flush()`.
  - synchronization: `vmw_fifo_wait[_noirq]()`, `vmw_cmd_send_fence()`.
  - query barrier helpers: `vmw_cmd_emit_dummy_[legacy|gb]_query()`, `vmw_cmd_emit_dummy_query()`.
- Dependencies: SVGA registers/FIFO memory, optional `vmw_cmdbuf_*` manager, IRQ waiter helpers, fence manager, dummy query BO.
- Integration role: lowest-level producer of device commands; every higher resource/context/binding path eventually reaches these reserve/commit entry points.
- Risks:
  - FIFO reserve/commit logic must preserve wraparound semantics and reserved-space protocol exactly.
  - local FIFO path mixes mutexes, rwsem, memory barriers, and interrupt-driven wakeups; easy area for concurrency regressions.
  - `vmw_cmd_ctx_reserve()` returns `NULL` if a context ID is requested but command buffers are unavailable.
- Study notes: split the file mentally into three layers: capability probing, FIFO engine, and thin dispatch wrappers that choose FIFO vs command-buffer manager.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf.c`
- Purpose: implements the modern SVGA command-buffer manager, including buffer allocation, queueing, submission, completion processing, preemption, restart after device-reported command errors, and small inline kernel submissions.
- Important symbols:
  - manager state: `struct vmw_cmdbuf_man`, per-context queues `struct vmw_cmdbuf_context`, per-buffer metadata `struct vmw_cmdbuf_header`.
  - allocation paths: inline space (`VMW_CMDBUF_INLINE_SIZE`, `vmw_cmdbuf_space_inline()`), pooled space (`vmw_cmdbuf_space_pool()`), and public `vmw_cmdbuf_alloc()`.
  - current-buffer fast path: `vmw_cmdbuf_reserve_cur()`, `vmw_cmdbuf_commit_cur()`, `__vmw_cmdbuf_cur_flush()`.
  - submission/processing: `vmw_cmdbuf_ctx_add()`, `vmw_cmdbuf_ctx_submit()`, `vmw_cmdbuf_ctx_process()`, `vmw_cmdbuf_man_process()`, `vmw_cmdbuf_irqthread()`.
  - error recovery: `vmw_cmdbuf_work_func()` parses the failed command, skips it, preempts contexts, requeues remaining work.
  - lifecycle: `vmw_cmdbuf_man_create()`, `vmw_cmdbuf_set_pool_size()`, `vmw_cmdbuf_remove_pool()`, `vmw_cmdbuf_man_destroy()`, `vmw_cmdbuf_idle()`.
- Dependencies: DMA pools, DRM MM allocator, vmwgfx BO API for MOB-backed pools, SVGA command-buffer registers/status enums, IRQ waiter infrastructure.
- Integration role: alternative to direct FIFO writes for both kernel-generated commands and device-context command streams; `vmw_cmd.c` dispatches into it when `dev_priv->cman` exists.
- Risks:
  - recovery path is complex: it mutates command buffer pointers/lengths after `errorOffset`, preempts all contexts, then restarts queues.
  - allocation starvation is handled with `space_mutex`; large requests can block on pool space and rely on IRQ-driven reclamation.
  - inline and pooled headers have different freeing rules; misuse of `inline_space` is fatal.
- Study notes: trace the data flow `reserve -> write command bytes -> commit -> queue -> hardware status -> free/restart`. The “current buffer” is a special batching cache for small kernel submissions.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf_res.c`
- Purpose: tracks “command-buffer managed resources” keyed by user-visible IDs so execbuf staging can atomically add/remove them and either commit or revert after submission outcome.
- Important symbols:
  - `struct vmw_cmdbuf_res`: one tracked resource entry with hash/list links, `state`, and a refcounted `res`.
  - `struct vmw_cmdbuf_res_manager`: hash table plus committed list.
  - lookup/staging APIs: `vmw_cmdbuf_res_lookup()`, `vmw_cmdbuf_res_add()`, `vmw_cmdbuf_res_remove()`.
  - transaction completion: `vmw_cmdbuf_res_commit()` and `vmw_cmdbuf_res_revert()`.
  - manager lifecycle: `vmw_cmdbuf_res_man_create()`, `vmw_cmdbuf_res_man_destroy()`.
- Dependencies: vmwgfx hash items, `vmw_resource_reference/unreference()`, `commit_notify` callbacks on resources, Linux hash tables/lists.
- Integration role: per-context/resource bookkeeping for command-buffer-era object creation/destruction staging; context code owns one manager for guest-backed contexts.
- Risks:
  - comments note protection by `cmdbuf_mutex`; functions themselves do not lock.
  - `vmw_cmdbuf_res_lookup()` returns the stored `res` directly from hash traversal with no explicit ref bump in this excerpt.
  - add/remove semantics depend on correct `state` transitions between staging and committed lists.
- Study notes: treat this as a tiny transactional registry layered over `vmw_resource` references, not as a full allocator.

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
