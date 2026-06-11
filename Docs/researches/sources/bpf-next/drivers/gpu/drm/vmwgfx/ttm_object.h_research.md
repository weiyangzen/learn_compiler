# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/ttm_object.h

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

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
