# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/ttm_object.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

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
