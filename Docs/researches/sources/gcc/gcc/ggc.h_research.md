# Research: sources/gcc/gcc/ggc.h

## Purpose
`ggc.h` defines the public middle-end interface for GCC's garbage-collected heap and precompiled-header traversal hooks. It is the contract layer between generated GTY metadata, GC-aware allocators, root registration, mark/save/restore operations, and typed allocation helpers used throughout the compiler.

## Important APIs/Data Structures
- `ggc_root_tab`: root-table descriptor with base pointer, element count, stride, and callbacks for marking/PCH walking. Arrays terminate with `LAST_GGC_ROOT_TAB`.
- `gt_note_pointers`, `gt_handle_reorder`, `gt_pointer_walker`: callback types used by GTY-generated scanning and PCH relocation code.
- Root table registries: `gt_ggc_rtab[]`, `gt_ggc_deletable_rtab[]`, and `gt_pch_scalar_rtab[]`.
- Marking APIs: `ggc_set_mark`, `ggc_marked_p`, `ggc_mark`, `ggc_test_and_set_mark`.
- Allocation APIs: `ggc_internal_alloc`, `ggc_internal_cleared_alloc`, `ggc_realloc`, `ggc_free`, `ggc_alloc_string`, plus typed wrappers such as `ggc_alloc<T>`, `ggc_cleared_alloc<T>`, `ggc_vec_alloc<T>`, and `ggc_alloc_atomic`.
- Lifecycle and persistence APIs: `init_ggc`, `ggc_collect`, `ggc_trim`, `ggc_grow`, `gt_pch_save`, `gt_pch_restore`, `gt_clear_caches`, `ggc_common_finalize`.
- Finalization helpers: `finalize<T>`, `need_finalization_p<T>`, `ggc_delete`.

## Control Flow
Initialization starts with `init_ggc`, string pooling, and optional heuristic setup. Allocation sites generally go through typed inline wrappers, which decide whether to register destructors based on `need_finalization_p<T>()`. Collection is explicit via `ggc_collect`; marking walks roots through registered tables and GTY-generated callbacks. PCH save/restore flows use the `gt_pch_note_*` family plus traversal callbacks to serialize and later rebind GC-managed objects.

## Dependencies
- Includes generated type-descriptor support via `gtype-desc.h`.
- Relies on GCC memory-stat macros such as `CXX_MEM_STAT_INFO` and `PASS_MEM_STAT`.
- Couples to GTY-generated functions such as `gt_ggc_mx`, `gt_pch_nx`, and cache clearers emitted elsewhere.

## Integration Points
- Core compiler IR objects use the typed allocation wrappers declared here.
- Plugins can extend root reachability through `ggc_register_root_tab`.
- PCH machinery depends on the note/save/restore hooks to preserve GC objects across compiler sessions.
- Generated `gt-*` files include and call this API directly.

## Risks
- `ggc_marked_p` is only valid for GC-allocated memory; using stack or `malloc` pointers is explicitly invalid.
- The sentinel value checks in `ggc_mark`/`ggc_test_and_set_mark` mean callers must respect GCC's internal pointer conventions.
- `ggc_alloc_no_dtor` can bypass required destruction for non-trivial types; correctness becomes the caller's responsibility.
- Misdescribed root tables or traversal callbacks can silently cause leaks, stale pointers, or object loss during collection/PCH restore.

## Test/Build Signals
- This header is foundational and heavily inlined; breakage typically surfaces as widespread compile or link failures rather than isolated test regressions.
- GTY/PCH coverage and garbage-collection stability are the main behavioral signals for changes here.
- The inclusion of generated hooks and memory-stat macros means build health depends on correct gengtype output and consistent compiler configuration.
