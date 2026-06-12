# Research: sources/gcc/gcc/ggc-page.cc

## Purpose

`ggc-page.cc` implements GCC's main bag-of-pages garbage collector. It allocates GC-managed objects from page-local size classes, tracks liveness with per-page bitmaps, supports context depths, finalizers, sweeping, free-page caching, memory trimming, and collector-specific PCH heap serialization/deserialization.

## Important APIs/data structures

- Global allocator state: `struct ggc_globals G`
  - per-order page lists and tails
  - page lookup table
  - page/free-list caches
  - context-depth stacks
  - finalizer vectors
  - allocation and statistics counters
- Allocation metadata:
  - `page_entry`: page header with object order, bitmap, free count, hint, context depth, and list links
  - `free_list`: cached free pages for a given backing allocation size
  - `page_group` when malloc-backed page groups are used
- Finalization:
  - `finalizer`
  - `vec_finalizer`
- Fast size/indexing support:
  - `object_size_table`
  - `objects_per_page_table`
  - `inverse_table`
  - `size_lookup`
- Core APIs:
  - `init_ggc`
  - `ggc_internal_alloc`
  - `ggc_set_mark`
  - `ggc_marked_p`
  - `ggc_get_size`
  - `ggc_free`
  - `ggc_collect`
  - `ggc_trim`
  - `ggc_grow`
  - `ggc_print_statistics`
- Collector-specific PCH hooks:
  - `init_ggc_pch`
  - `ggc_pch_count_object`
  - `ggc_pch_total_size`
  - `ggc_pch_this_base`
  - `ggc_pch_alloc_object`
  - `ggc_pch_prepare_write`
  - `ggc_pch_write_object`
  - `ggc_pch_finish`
  - `ggc_pch_read`

## Control flow

1. Initialization:
   - `init_ggc` discovers page size, sets up lookup/free-list structures, initializes size-class tables and inverse division constants, and prepares depth-0 finalizer storage.
2. Allocation:
   - `ggc_internal_alloc` rounds requested size to an order, locates or allocates a `page_entry`, claims a free bitmap slot, updates statistics and Valgrind state, registers optional finalizers, and returns the object address.
3. Marking:
   - `ggc_set_mark` and the string-specialized `gt_ggc_m_S` set bitmap bits and decrement free counts.
   - `clear_marks` resets top-context mark state before a collection while preserving older-context bitmaps in `save_in_use`.
4. Collection:
   - `ggc_collect` applies the heuristic gate, trims other memory pools, releases stale free pages, fires plugin start/end callbacks, clears marks, marks roots through `ggc_mark_roots`, runs finalizers on dead objects, optionally prunes overhead stats, poisons free memory in checking modes, validates delayed frees, and finally sweeps pages.
   - `sweep_pages` frees empty top-context pages, reorders full/non-full pages, restores older-context in-use state, and recomputes live allocated bytes.
5. Free-page management:
   - `free_page`, `do_release_pages`, and `release_pages` move dead pages into reusable caches and optionally return backing memory to the OS via `munmap`, `madvise`, or page-group teardown.
6. PCH support:
   - the collector counts objects by size class, lays out serialized heap segments by order, writes padded objects, then reconstructs page tables and depth metadata in `ggc_pch_read` after restore.

## Dependencies

- Core compiler structures with GC-managed nodes: `tree.h`, `rtl.h`, `backend.h`, `cgraph.h`, `cfgloop.h`, `alias.h`, `memmodel.h`
- Common GC/private APIs: `ggc-internal.h`
- Diagnostics, flags, timing, plugins: `diagnostic-core.h`, `flags.h`, `timevar.h`, `plugin.h`
- Host OS facilities through `system.h`: `mmap`, `munmap`, `madvise`, page size, file descriptors, Valgrind annotations

## Integration points

- Receives root traversal and PCH orchestration from `ggc-common.cc`.
- Serves the entire compiler proper as the main GC allocator implementation.
- Exposes `ggc_marked_p` and finalizer behavior that are directly exercised by `ggc-tests.cc`.
- Cooperates with plugin callbacks (`PLUGIN_GGC_START`, `PLUGIN_GGC_END`) and with other allocators via `memory_block_pool::trim`.

## Risks

- The collector mixes low-level VM management, bitmap arithmetic, context-depth semantics, and object finalization; subtle bugs can manifest as use-after-free, leaks, mis-marking, or corrupted restored heaps.
- Pointer-to-page lookup is central and performance-sensitive; wrong page-table maintenance would break every mark/free/size operation.
- Context depth handling is nontrivial: top-context pages are collectible, lower-context pages are preserved with saved bitmaps and restored post-sweep.
- Finalizers run on unmarked objects before sweep and are explicitly unsafe for touching other GC objects in arbitrary order.
- PCH restore intentionally treats loaded pages as depth 0 and shifts existing pages to depth 1, so any mistake in `move_ptes_to_front` or page-table reconstruction could produce persistent heap corruption.

## Test/build signals

- The file contains many assertions around page lookup, alignment, context-depth invariants, and relocation math.
- Diagnostic output hooks and statistics printers provide runtime observability in checking or verbose builds.
- Real confidence comes from bootstrap, PCH round-trip coverage, plugin-enabled runs, and the dedicated selftests in `ggc-tests.cc`.
- Conditional code paths (`ENABLE_GC_CHECKING`, `ENABLE_GC_ALWAYS_COLLECT`, mmap vs malloc-backed pages, madvise support) imply broad configuration coverage is necessary to exercise all behavior.
