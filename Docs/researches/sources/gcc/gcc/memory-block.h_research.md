# Research: sources/gcc/gcc/memory-block.h

## Purpose
Declares and partly implements a shared free-list-based pool for fixed-size allocation blocks so separate GCC memory pools can reuse chunks instead of repeatedly calling `malloc`/`free`.

## Important APIs/data structures
- Class `memory_block_pool` with constants:
  - `block_size = 64 * 1024`
  - `freelist_size = 1024 * 1024 / block_size`
- Inline APIs `allocate()` and `release(void *)`.
- Maintenance APIs `trim(int)` and `reduce_free_list(int)`.
- Nested `block_list` node type for the free list.
- External hooks `mempool_obstack_chunk_alloc` and `mempool_obstack_chunk_free`.

## Control flow
- `allocate()` either reuses the head of the singleton free list or allocates a fresh `block_size` chunk.
- `release()` placement-news a `block_list` header into the returned block, pushes it onto the free list, and marks most of the block inaccessible to Valgrind.

## Dependencies
- Depends on GCC allocation macros like `XNEWVEC` and Valgrind helper macros.
- Implemented by `memory-block.cc`.

## Integration points
- Shared by pool allocators and obstack users that can work with the fixed chunk size.
- Valgrind annotations are part of the debugging/instrumentation integration.

## Risks
- The singleton free list assumes all pooled blocks have identical size and compatible lifetime expectations.
- Inline logic means ABI and behavior changes in this header can fan out broadly at compile time.
- Thread-safety is not addressed here.

## Test/build signals
- Successful inclusion and inlining across GCC allocator users is the build signal.
- Memory-debug tools such as Valgrind provide extra runtime validation of the access-state transitions.
