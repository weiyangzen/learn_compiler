## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is a partial view of a Maple Tree regression test. Most of it is static operation data: arrays `set35` through `set43`, plus the tail of a previous set. Each array encodes a sequence of range operations using visible tokens `STORE`, `SNULL`, and `ERASE`, followed by start/end unsigned long bounds. The ranges include high user-space-like addresses, 32-bit address ranges, dense adjacent ranges, repeated inserts/nulls, and erase-heavy cleanup sequences.

Important visible symbols and configuration:

- `static const unsigned long set35[]` ... `set43[]`: scripted test traces consumed by `check_erase2_testset()`.
- `STORE`, `SNULL`, `ERASE`: operation markers embedded in the unsigned long arrays.
- `MA_STATE(mas, mt, 0, 0)`: initializes a Maple Tree iterator/state object for tree `mt`.
- `mt_init_flags(mt, 0)` and `mt_init_flags(mt, MT_FLAGS_ALLOC_RANGE)`: reset the tree under normal and allocation-range modes.
- `mt_set_non_kernel(...)`: toggles non-kernel address handling with values such as `2`, `3`, `99`, and `100`.
- `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))`: main replay/assertion helper for each operation trace.
- `mas_empty_area_rev(&mas, min, max, size)`: reverse empty-area search; visible assertions check `mas.last`.
- `mt_find()`, `mtree_erase()`, `mtree_destroy()`: direct tree query, deletion, and teardown operations.
- `rcu_read_lock()`, `rcu_read_unlock()`, `rcu_barrier()`: test-side synchronization around Maple Tree iteration/destruction.
- `mas_for_each(&mas, entry, ULONG_MAX)`: full-tree iteration; skips `xa_is_zero(entry)`.
- `MT_BUG_ON()` and `BUG_ON()`: assertion mechanisms used to fail the test.

Dependencies visible from use are the Maple Tree API, XArray zero-entry representation, RCU primitives, kernel-style assertion macros, and array sizing helpers. Their definitions are not in this chunk, so exact behavior is not visible here.

Integration role: this code replays saved pathological address-map traces against Maple Tree erase, store, nulling, iteration, lookup, and reverse-gap-search behavior. The comments identify specific regressions: `set16` targets “limit updating at slot 0”; `set17` targets backwards walking and trailing null accounting; `set42` includes an `mmap: unmapped_area_topdown` diagnostic where a gap calculation around `4041162752` was previously suspect.

Risks and maintenance notes:

- The arrays are opaque fixture data; accidental edits to a single bound or operation token can invalidate a regression case without obvious compile-time failure.
- Many ranges exceed 32-bit values, so behavior depends on `unsigned long` width and target test configuration.
- Repeated `SNULL`/`STORE` patterns appear intentional for edge cases, not dead duplication.
- The visible chunk ends mid-statement at `mt_set_non_kernel(0`, so cleanup/assertions after `set17` cannot be verified from this view.
- `ptr` is initialized but not used in the visible chunk; it may be used outside the chunk.

Study notes: read the operation arrays as replay logs rather than hand-written algorithms. The executable logic is the short harness after `set43`: initialize tree mode, replay one trace, optionally run targeted lookup/iteration/gap-search assertions, synchronize RCU, destroy tree, then repeat with the next trace.
