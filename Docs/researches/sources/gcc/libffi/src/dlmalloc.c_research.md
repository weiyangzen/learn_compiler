# Research: sources/gcc/libffi/src/dlmalloc.c

## Purpose
This file vendors Doug Lea's `dlmalloc` allocator and serves as libffi's internal executable-closure allocator backend when hardened memory mappings are required. In this subtree it is compiled with `USE_DL_PREFIX`, `USE_LOCKS`, and custom `mmap`/`munmap` hooks supplied by `closures.c`.

## Important APIs/Data Structures
- Public prefixed allocator entry points: `dlmalloc`, `dlfree`, `dlcalloc`, `dlrealloc`, `dlmemalign`, `dlvalloc`, `dlpvalloc`, `dlmallopt`, `dlmalloc_trim`, `dlmalloc_usable_size`, `dlmalloc_stats`, `dlmallinfo`, `dlmalloc_footprint`, `dlmalloc_max_footprint`.
- Optional mspace API: `create_mspace`, `destroy_mspace`, `mspace_malloc`, `mspace_free`, and related helpers.
- Core structures:
  - `struct malloc_chunk`: boundary-tag chunk header used for in-use and free chunks.
  - `struct malloc_tree_chunk`: enlarged node for tree bins holding large free chunks.
  - `struct malloc_segment`: non-contiguous heap segment descriptor; in libffi builds it may also store an executable-segment offset.
  - `struct malloc_state`: allocator arena state, including small bins, tree bins, top chunk, designated victim chunk, statistics, and segment list.
  - `struct malloc_params`: global tuning and page-size parameters.

## Control Flow
- Initialization runs lazily through `init_mparams`, which sets page size, granularity, thresholds, magic values, and the global arena lock state.
- Allocation fast paths search small bins, then tree bins, then the designated-victim chunk, then split the top chunk, and finally call `sys_alloc`.
- `sys_alloc` requests memory from `MORECORE` or `MMAP`, tries to merge new segments, creates fenceposts when adding non-contiguous segments, and updates the top chunk.
- `dlfree` consolidates backward and forward neighbors, special-cases mmapped chunks, `dv`, and `top`, optionally trims the heap, and reinserts free chunks into bins.
- Debug-only paths verify heap invariants over chunk headers, bin membership, tree structure, and segment accounting.

## Dependencies
- System interfaces: `mmap`/`munmap` or equivalents, optional `mremap`, `sbrk`-style `MORECORE`, locking primitives, time/random sources, and standard C library routines.
- In the libffi embedding, `closures.c` redefines `mmap` and `munmap` to pair writable and executable mappings and compiles this file directly with custom macros.

## Integration Points
- `closures.c` depends on `segment_holding`, segment exec-offset metadata, and the prefixed allocator entry points to allocate closure payloads in writable memory while tracking corresponding executable mappings.
- `ffi_closure_alloc`/`ffi_closure_free` in `closures.c` are thin wrappers around `dlmalloc`/`dlfree` in hardened configurations.
- The prefixed naming prevents collisions with the system allocator while allowing this file to remain otherwise self-contained.

## Risks
- This is macro-heavy, stateful allocator code; small embedding changes can alter invariants globally.
- The libffi-specific executable-offset extension in `malloc_segment` adds extra coupling to segment merge/unmap logic.
- Error handling defaults to abort-style behavior on heap corruption, which is good for integrity but severe for embedders.
- The file is large and highly conditional, so unused branches can rot on uncommon platforms or compile options.

## Test/Build Signals
- The source contains extensive `DEBUG` invariant checkers and statistics routines, which are strong internal validation aids when enabled.
- No direct unit tests are embedded here; practical confidence comes from libffi closure-allocation stress, heap-corruption tests, and platform builds covering mmap- and morecore-based paths.
- Build-time macros materially change semantics, especially `USE_LOCKS`, `FOOTERS`, `HAVE_MMAP`, `HAVE_MORECORE`, and the libffi executable-mapping hooks.
