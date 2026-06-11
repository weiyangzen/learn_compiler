## `sources/mold/third-party/mimalloc/include/mimalloc/types.h`
- Central internal ABI/type header for mimalloc. It defines build-mode knobs, size-class geometry, and the core structs that all allocator code shares: `mi_page_t`, `mi_segment_t`, `mi_heap_t`, `mi_tld_t`, `mi_subproc_t`, `mi_memid_t`, commit masks, page queues, and span queues.
- Important configuration macros are compile-time policy switches: `MI_SECURE`, `MI_DEBUG`, `MI_GUARDED`, `MI_PADDING`, `MI_ENCODE_FREELIST`, and pointer/size derived constants such as `MI_SEGMENT_SHIFT`, `MI_SMALL_PAGE_SHIFT`, `MI_MEDIUM_PAGE_SHIFT`, `MI_MAX_ALIGN_GUARANTEE`, `MI_BLOCK_ALIGNMENT_MAX`, `MI_MAX_ALLOC_SIZE`.
- Dependencies are low-level and pervasive: `<mimalloc-stats.h>` for statistics structs, `"atomic.h"` for `_Atomic`, and standard integer/size headers. This file is effectively the shared contract between `alloc`, `free`, `heap`, `arena`, and segment/page code.
- Integration role is layout-sensitive: several comments call out “must be first field” or size assumptions used by fast paths and page/segment lookup code. Struct field order is part of allocator behavior, not just style.
- Risks/study notes: visible compile-time typo `MI_SEGMENT_SLIZE_SIZE` in the `MI_MAX_ALLOC_SIZE` guard looks suspicious and would be a hard failure unless defined elsewhere. There are also strong assumptions about pointer size, bin count (`MI_BIN_HUGE == 73U`), and bitfield/atomic layout that make this header ABI-fragile across ports.

## `sources/mold/third-party/mimalloc/mimalloc.pc.in`
- `pkg-config` template for downstream consumers linking against mimalloc.
- Important placeholders are `@CMAKE_INSTALL_PREFIX@`, `@mi_pc_libdir@`, `@mi_pc_includedir@`, `@PROJECT_NAME@`, `@PACKAGE_VERSION@`, `@mi_libname@`, and `@mi_pc_libraries@`.
- Integration role is packaging/build-system facing rather than runtime: it exposes include flags and link flags to external projects.
- Risk is mostly configuration drift: if CMake substitution or private library dependency propagation is wrong, consumers will build/link incorrectly even though allocator sources are fine.

## `sources/mold/third-party/mimalloc/src/alloc-aligned.c`
- Implements aligned allocation and aligned reallocation entry points (`mi_malloc_aligned*`, `mi_zalloc_aligned*`, `mi_calloc_aligned*`, `mi_realloc_aligned*`, heap-scoped variants included).
- Key logic lives in `mi_malloc_is_naturally_aligned`, `mi_heap_malloc_zero_aligned_at_overalloc`, and `mi_heap_malloc_zero_aligned_at_generic`. Fast path reuses ordinary allocation when size-class/page alignment already guarantees the requested alignment; fallback over-allocates and shifts within the block.
- Dependencies are on internal allocation primitives and metadata helpers: `_mi_heap_malloc_zero`, `_mi_heap_malloc_zero_ex`, `_mi_heap_get_free_small_page`, `_mi_ptr_page`, `_mi_page_ptr_unalign`, `_mi_padding_shrink`, guard-page helpers, and tracking macros.
- Integration role is to bridge public aligned APIs onto the page/segment allocator without requiring a dedicated aligned-object page format. It also cooperates with padding, tracking, huge segments, and guarded allocations.
- Risks/study notes: alignment `> MI_BLOCK_ALIGNMENT_MAX` takes a special huge-page path and rejects nonzero `offset`; correctness depends on `has_aligned` bookkeeping and `_mi_page_ptr_unalign`. Zeroing semantics for huge aligned allocations are intentionally delayed until after alignment because not all overallocated memory may be committed.

## `sources/mold/third-party/mimalloc/src/alloc-override.c`
- Provides libc/C++ operator override glue when `MI_MALLOC_OVERRIDE` is enabled, but only when included from `alloc.c`.
- Important symbols/macros are the forwarding/aliasing helpers (`MI_FORWARD*`), Apple interposition tables, exported `malloc/calloc/realloc/free` shims, C++ `new/delete` overloads, and GNU/Clang Itanium-mangled operator symbols for C builds.
- Dependencies are heavily platform- and toolchain-specific: GCC/Clang alias attributes, Apple `__interpose`, glibc/`__libc_*` hooks, WASI hooks, C++ ABI mangled names, and mimalloc public APIs such as `mi_malloc`, `mi_free`, `mi_new_aligned`, `mi_posix_memalign`.
- Integration role is process-wide allocator replacement. It is the boundary between mimalloc internals and host runtime symbol resolution.
- Risks/study notes: override behavior is conditional and subtle across Apple, Linux, Windows, C vs C++, static vs shared linking, and tracking builds. Mismatched build flags here can produce partial interposition, duplicate symbols, or runtime allocator mixing.

## `sources/mold/third-party/mimalloc/src/alloc-posix.c`
- Implements mimalloc-prefixed POSIX/Unix convenience APIs such as `mi_posix_memalign`, `mi_memalign`, `mi_valloc`, `mi_pvalloc`, `mi_aligned_alloc`, `mi_reallocarray`, `mi_reallocarr`, `mi_dupenv_s`, and wide-string duplication helpers.
- Important behaviors: `mi_posix_memalign` preserves `*p` on error, validates natural alignment and power-of-two alignment, and maps failures to `EINVAL`/`ENOMEM`; `mi_aligned_alloc` deliberately relaxes the strict C11 size-multiple-of-alignment rule for compatibility.
- Dependencies are mostly thin wrappers over public mimalloc allocation APIs plus OS helpers like `_mi_os_page_size`, `getenv`, and `_wgetenv`.
- Integration role is compatibility: these functions are used directly by callers and also by the override layer in `alloc-override.c`.
- Risks/study notes: API semantics intentionally diverge from strict standards in a few places for ecosystem compatibility. `mi_cfree` only frees pointers that `mi_is_in_heap_region` recognizes, which is safer for mixed allocators but may silently no-op on foreign pointers.

## `sources/mold/third-party/mimalloc/src/alloc.c`
- Core allocation implementation file. It houses the fast page-pop allocator, general malloc/calloc/realloc/new logic, `strdup`/`realpath` helpers, guarded allocation support, and includes `alloc-override.c` plus `free.c` so override aliases can see final symbols.
- Important symbols are `_mi_page_malloc_zero`, `mi_heap_malloc_small_zero`, `_mi_heap_malloc_zero_ex`, `_mi_heap_realloc_zero`, `mi_heap_try_new`, `mi_new*`, and guarded helpers like `_mi_heap_malloc_guarded`.
- Dependencies span nearly all allocator subsystems: page metadata, tracking, stats, padding, OS page size/protection, thread/default-heap primitives, and free logic through the textual include of `free.c`.
- Integration role is the public allocation front door. Small allocations stay on a tight fast path; larger, guarded, or aligned cases fall into generic/segment logic. C++ `new` behavior is also centralized here via `new_handler` loops.
- Risks/study notes: this file relies on inline/codegen-sensitive structure. The inclusion model (`#include "free.c"` and `alloc-override.c`) is nonstandard but deliberate. Guarded allocation manipulates block layout and OS protection, so it is tightly coupled to `free.c`’s unguarding and usable-size logic.

## `sources/mold/third-party/mimalloc/src/arena-abandon.c`
- Implements abandonment and reclamation of segments, split between arena-backed segments and OS-backed segments outside arenas.
- Important symbols are `_mi_arena_segment_clear_abandoned`, `_mi_arena_segment_mark_abandoned`, cursor traversal helpers (`_mi_arena_field_cursor_init`, `_mi_arena_segment_clear_abandoned_next`), and `mi_abandoned_visit_blocks`.
- Dependencies are on `mi_arena_t` internals, arena bitmaps, `mi_subproc_t` abandoned OS lists, locks, and segment/block visiting APIs. It is included from `arena.c` so it can see private arena layout.
- Integration role is cross-thread lifetime recovery: abandoned segments are marked when owning threads die, then later reclaimed by freeing threads or by explicit visiting/reclaim passes.
- Risks/study notes: concurrency is the main complexity. Arena-backed abandonment is lock-free bitmap state; OS-backed abandonment uses explicit doubly linked lists plus locks. Correct sub-process ownership checks are essential to avoid reclaiming segments into the wrong subproc.

## `sources/mold/third-party/mimalloc/src/arena.c`
- Implements shared “arena” management: reserving large OS regions, carving them into `MI_ARENA_BLOCK_SIZE` blocks, concurrent bitmap-based allocation/free, delayed purging, debug inspection, and huge-page reservation APIs.
- Important symbols include private `mi_arena_t`, `_mi_arena_alloc_aligned`, `_mi_arena_free`, `mi_manage_os_memory_ex`, `mi_reserve_os_memory_ex`, purge helpers, and huge-page reservation entry points.
- Dependencies are on bitmap primitives, OS allocation/commit/purge APIs, options, stats, and the abandonment code pulled in from `arena-abandon.c`.
- Integration role is the allocator’s coarse-grained backing store for large objects and reserved memory pools. Normal segment allocation can come from arenas instead of direct OS mappings, and arenas also host externally managed memory.
- Risks/study notes: this is one of the main concurrent subsystems. State is split across multiple bitmaps (`inuse`, `dirty`, `committed`, `purge`, `abandoned`), so bugs can manifest as stale commit tracking, double-free detection failures, or missed purges. `MI_ARENA_BLOCK_SIZE` is tied directly to `MI_SEGMENT_SIZE`, so header-level geometry changes cascade here.

## `sources/mold/third-party/mimalloc/src/bitmap.c`
- Provides the concurrent bitmap implementation used by arena allocation and other claim/unclaim workflows.
- Important functions are `_mi_bitmap_try_find_claim_field`, `_mi_bitmap_try_find_from_claim`, `_mi_bitmap_claim`, `_mi_bitmap_unclaim`, `_mi_bitmap_try_claim`, and the `_across` variants for sequences spanning multiple bitmap fields.
- Dependencies are atomic primitives, internal bit-scan helpers (`mi_ctz`, `mi_clz`), stats, and bitmap index helpers from `bitmap.h`.
- Integration role is foundational concurrency infrastructure: arena block allocation, purge scheduling, abandonment marking, and reclaim all depend on these atomic bit operations.
- Risks/study notes: cross-field claiming is the trickiest path and uses partial claims plus rollback/retry. The code is performance-oriented and assumes machine-word atomicity and careful memory ordering; subtle races here would corrupt allocator-global state.

## `sources/mold/third-party/mimalloc/src/bitmap.h`
- Public internal header for the bitmap subsystem, defining `mi_bitmap_field_t`, `mi_bitmap_t`, `mi_bitmap_index_t`, index conversion helpers, and all bitmap function prototypes.
- Important configuration is `MI_BITMAP_FIELD_BITS` and `MI_BITMAP_FIELD_FULL`, derived from `MI_SIZE_SIZE`, which ties bitmap width to machine word size.
- Dependencies are minimal but crucial: it assumes `size_t`, `_Atomic`, and `mi_assert_internal` are already available through included mimalloc headers.
- Integration role is to give arena and other low-level code a compact, index-based API for concurrent bitmaps.
- Risks/study notes: callers must understand the distinction between single-field operations and `_across` operations. The index helpers intentionally encode a global bit position, not a `(field,bit)` struct, which keeps the API small but makes misuse easy if count/range assumptions are wrong.

## `sources/mold/third-party/mimalloc/src/free.c`
- Core free-path implementation, included from `alloc.c`. It covers local frees, cross-thread frees, aligned/guarded pointer normalization, usable-size calculation, padding overflow checks, delayed free queues, and secure/debug double-free detection.
- Important symbols are `mi_free`, `_mi_free_generic`, `_mi_page_ptr_unalign`, `mi_free_block_local`, `mi_free_block_mt`, `_mi_free_delayed_block`, `mi_usable_size`, `_mi_padding_shrink`, and the padding/double-free helpers.
- Dependencies are dense: segment/page lookup, thread ownership, page state flags, tracking, stats, OS unprotect for guarded pages, and heap delayed-free lists.
- Integration role is to safely reverse all allocation variants. The fast path is minimal for same-thread, non-full, non-aligned frees; everything else funnels through slower generic handling.
- Risks/study notes: multi-threaded free is a key correctness hotspot. It mixes page-local atomic queues with heap-level delayed queues and abandoned-segment reclaim. `mi_page_has_aligned` cannot always be trusted in MT paths, so some code deliberately always unaligns to avoid races.

## `sources/mold/third-party/mimalloc/src/heap.c`
- Manages heap objects as first-class allocators: creation, deletion/destruction, collection, ownership checks, block/page visiting, and page transfer between heaps.
- Important symbols are `mi_heap_collect`, `_mi_heap_collect_abandon`, `_mi_heap_init`, `mi_heap_new*`, `mi_heap_destroy`, `mi_heap_delete`, `mi_heap_set_default`, `mi_heap_visit_blocks`, and helpers like `mi_heap_absorb`.
- Dependencies include thread/default-heap primitives, page queues, segment collection/reclaim, delayed frees, stats, and visiting APIs.
- Integration role is the per-thread/per-tag organization layer above pages. Multiple heaps can share thread-local segments but maintain separate page queues and tags.
- Risks/study notes: destroy vs delete semantics matter. `mi_heap_destroy` force-frees live allocations only for heaps created with `allow_destroy`; `mi_heap_delete` preserves live blocks by transferring/abandoning pages. Cross-thread safety is intentionally limited for many analysis helpers.

## `sources/mold/third-party/mimalloc/src/init.c`
- Initializes global and thread-local allocator state, defines static empty/main heap objects, sub-process support, thread metadata caching, and process/thread lifecycle hooks.
- Important symbols are `_mi_heap_empty`, `_mi_heap_main`, `_mi_page_empty`, `mi_thread_init`, `_mi_thread_done`, `mi_process_init`, `_mi_process_done`, `_mi_heap_set_default_direct`, and thread metadata cache helpers.
- Dependencies are on OS init, primitive TLS/thread hooks, options, stats, tracking, arena metadata allocation, and random initialization.
- Integration role is bootstrapping and teardown. It ensures allocation can work before normal runtime facilities are fully available and arranges automatic per-thread cleanup where the platform supports it.
- Risks/study notes: startup/shutdown ordering is delicate, especially with allocator overriding, DLL/shared-library unload, and preloading. The main heap is statically provisioned specifically to avoid recursive allocation during TLS/runtime setup.
