# Research: sources/gcc/gcc/alloc-pool.h

## Purpose
`alloc-pool.h` implements GCC's fixed-size object pool allocator templates. It provides block-based allocation, free-list recycling, optional checking/Valgrind instrumentation, and memory-usage accounting for compiler subsystems that allocate many same-sized objects.

## Important APIs/Data Structures
- Statistics and globals:
  - `after_memory_report`
  - `last_id`
  - `pool_allocator_usage`
  - `dump_alloc_pool_statistics()`
- `pool_usage`: extends `mem_usage` with `m_element_size` and `m_pool_name`, plus formatting helpers for statistics dumps.
- `base_pool_allocator<TBlockAllocator>`:
  - internal `allocation_pool_list` free-list node
  - internal `allocation_object` wrapper carrying optional pool id and aligned payload union
  - key state: free lists, block list, element counts, block counts, location metadata, initialization flag
  - key methods: `initialize`, `allocate`, `remove`, `release`, `release_if_empty`, `num_elts_current`
- `pool_allocator`: alias for `base_pool_allocator<memory_block_pool>`
- `object_allocator<T>`: typed wrapper that constructs/destructs `T` around pool storage
- `alloc_pool_descriptor`: coarse usage summary structure
- placement `operator new(size_t, object_allocator<T>&)` helper

## Control Flow
- Construction stores metadata only; actual pool setup is lazy.
- `initialize()`:
  - validates inputs,
  - inflates object size to fit free-list metadata and 8-byte alignment,
  - registers statistics descriptors when enabled,
  - computes elements per block from `TBlockAllocator::block_size`,
  - allocates a unique nonzero pool id.
- `allocate()`:
  - lazily calls `initialize()`,
  - updates statistics,
  - allocates a new backing block if neither the returned-free list nor virgin space can satisfy the request,
  - converts virgin storage into a reusable free-list node,
  - pops one node from the free list, marks it allocated, and returns payload memory.
- `remove()`:
  - validates ownership/count invariants in checking builds,
  - optionally poisons memory with `0xaf`,
  - pushes the object back onto the free list,
  - marks memory inaccessible for Valgrind,
  - updates statistics.
- `release()` walks all blocks and returns them to the block allocator, then clears allocator state.
- `object_allocator<T>` layers default-construction, raw allocation, destruction, and convenience counting over `pool_allocator`.

## Dependencies
- `memory-block.h` for the default block allocator and block size.
- `options.h` for `flag_checking`.
- GCC memory-statistics infrastructure via `mem_usage`, `mem_alloc_description`, `mem_location`, and related macros.
- Optional Valgrind annotations and `CHECKING_P`/`GATHER_STATISTICS` compile-time feature flags.

## Integration Points
- Intended for pervasive use in GCC subsystems that create large numbers of uniform objects.
- `pool_allocator_usage` connects allocator events to memory reporting.
- The typed `object_allocator<T>` makes the pool usable by normal C++ object code without exposing raw pool internals.
- Placement `operator new` supports types without default constructors while still routing storage through the pool.

## Risks
- The allocator assumes fixed-size homogeneous objects; using it for variable-sized payloads would violate layout assumptions.
- Lazy initialization and global id assignment make behavior sensitive to construction order in static-storage contexts.
- `remove()` requires the exact pool-owning object in checking mode; cross-pool frees are caught only when checks are enabled.
- `release_if_empty()` only frees blocks when every element has been returned, so sparse lifetime patterns can retain memory.
- Statistics intentionally undercount some overhead, as noted by `alloc_pool_descriptor`.

## Test/Build Signals
- Rich defensive instrumentation through `gcc_checking_assert`, `flag_checking`, object id tagging, memory poisoning, and Valgrind annotations.
- Runtime statistics can be enabled with `GATHER_STATISTICS`.
- No file-local selftests; reliability depends on checking builds and integration coverage across allocator users.
