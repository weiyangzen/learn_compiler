# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/src/rmgr_vbuf.c

Source group: `group-003329-2f9517cfbf37`
Grouped report: `Docs/researches/groups/group-003329-2f9517cfbf37_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/rmgr/src/rmgr_vbuf.c`

Purpose: host-side video-buffer resource manager with reference counting, optional copy-on-write, and optional recycling of HMM-backed buffers.

- Important symbols/configuration:
  - `NUM_HANDLES` and static `handle_table[]` form a fixed global handle registry.
  - Pools:
    - `refpool`: plain refcounted sharing.
    - `writepool`: `copy_on_write = true`.
    - `hmmbufferpool`: `copy_on_write = true`, `recycle = true`, `size = 32`.
  - Exported globals `vbuf_ref`, `vbuf_write`, `hmm_buffer_pool` expose those pools to other code.
  - `ia_css_rmgr_refcount_retain_vbuf()` moves first-use handles into `handle_table` and increments `count`.
  - `ia_css_rmgr_acq_vbuf()` implements copy-on-write: shared buffers are released and replaced with a recycled or newly allocated HMM buffer.
  - `ia_css_rmgr_rel_vbuf()` frees or recycles when refcount reaches 1, then drops the final reference.

- Dependencies:
  - HMM allocator API: `hmm_alloc()`, `hmm_free()`.
  - Kernel allocation helpers: `kvmalloc()`, `kvfree()`, `GFP_KERNEL`.
  - AtomISP types and logging/assert infrastructure from `ia_css_rmgr.h`, `type_support.h`, `assert_support.h`, `ia_css_debug.h`.

- Integration role:
  - Central ownership layer between higher-level ISP runtime code and raw HMM memory.
  - Lets clients choose sharing semantics via different pools without duplicating lifetime logic.

- Risks:
  - Global `handle_table` and pools are unsynchronized; concurrent callers would race.
  - `ia_css_rmgr_init_vbuf()` always resets the global handle table, even when initializing just one pool.
  - `rmgr_push_handle()` asserts pool space; recycling exhaustion is a hard failure in assert-enabled builds.
  - `rmgr_pop_handle()` matches only on `size`, so recycled buffers are interchangeable solely by size.
  - `ia_css_rmgr_rel_vbuf()` sets `*handle = NULL` after `ia_css_rmgr_refcount_release_vbuf()` already may null it; harmless but redundant.
  - Error path on handle-table exhaustion logs and returns without preserving a managed handle.

- Study notes:
  - Read as two layers: handle metadata management (`retain/release`) and pool policy (`acq/rel`, recycle push/pop).
  - The temporary stack handle `h` in `ia_css_rmgr_acq_vbuf()` is only a carrier for `size` until `retain` installs a real table-backed handle.
