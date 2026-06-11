# Research: sources/bpf-next/include/linux/xarray.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/xarray.h`
- Purpose: main public header for the kernel XArray, a lock-aware, RCU-friendly indexed container replacing radix-tree style use cases.
- Important encoding helpers: low bits classify entries as plain pointers, value entries (`xa_mk_value`/`xa_to_value`), tagged pointers (`xa_tag_pointer`), or internal entries (`xa_mk_internal`). Special internals include `XA_ZERO_ENTRY` and `XA_RETRY_ENTRY`; `xa_is_err()`/`xa_err()` map some internal values to errno-like results.
- Core structures: `struct xarray` holds `xa_lock`, `xa_flags`, and the RCU head pointer; `struct xa_node` is the internal tree node with slots and per-mark bitmaps; `struct xa_state` is the advanced cursor/walk state used by the xas API.
- Configuration: flags such as `XA_FLAGS_ALLOC`, `XA_FLAGS_ALLOC1`, `XA_FLAGS_LOCK_IRQ/BH`, and mark bits alter allocator and locking behavior. `CONFIG_XARRAY_MULTI` gates multi-index entry support; `CONFIG_BASE_SMALL` changes `XA_CHUNK_SHIFT`; `XA_DEBUG` enables dump+BUG assertions.
- API layers: the normal API (`xa_load/store/erase/find/alloc/reserve/...`) wraps lock acquisition and may sleep on allocation. The advanced API (`xas_*`) exposes lower-level traversal, mark handling, retries, splitting, and callbacks for page-cache/swap-cache style users.
- Dependencies/integration: relies on RCU, spinlocks, lockdep, GFP allocation semantics, bit operations, and optional `list_lru` callbacks. The extensive inline wrappers show the header is performance-sensitive and intended to be compiled directly into callers.
- Risks: entry tagging is subtle. Storing internal entries through the normal API is explicitly forbidden; callers must distinguish NULL vs reserved zero entries; retry entries require restart logic; some helpers may drop locks to allocate memory. Multi-index behavior adds sibling entries, which complicates traversal and reload semantics.
- Study notes: separate “normal API” from “advanced API” mentally. The most important invariants are the low-bit entry encoding, lock/RCU expectations, and the difference between `xa_*` convenience wrappers and `__xa_*` functions that require the caller to hold `xa_lock`.
