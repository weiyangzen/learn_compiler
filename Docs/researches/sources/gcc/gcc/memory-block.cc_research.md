# Research: sources/gcc/gcc/memory-block.cc

## Purpose
Implements the backing logic for a shared fixed-size memory block pool used by GCC pool allocators and obstacks to recycle 64 KiB chunks efficiently.

## Important APIs/data structures
- Singleton instance `memory_block_pool::instance`.
- Methods `memory_block_pool::reduce_free_list` and `memory_block_pool::trim`.
- Obstack hooks `mempool_obstack_chunk_alloc` and `mempool_obstack_chunk_free`.

## Control flow
- Construction initializes the free-list head to `NULL`.
- `reduce_free_list` skips a requested number of cached blocks, detaches the rest, and returns them to `malloc` via `XDELETEVEC`.
- `mempool_obstack_chunk_alloc` dispatches to the shared pool only when the requested chunk size matches `block_size`; otherwise it allocates directly.
- `mempool_obstack_chunk_free` infers the chunk size from `_obstack_chunk::limit` and returns matching blocks to the pool or frees them directly.

## Dependencies
- Includes `memory-block.h` and `obstack.h`, plus GCC allocation helpers from `system.h`/`coretypes.h`.

## Integration points
- Supplies the implementation behind the inline API in `memory-block.h`.
- Integrates with obstack allocation by exporting chunk alloc/free hooks.

## Risks
- Size inference in `mempool_obstack_chunk_free` depends on obstack chunk layout remaining compatible.
- The pool is global and unsynchronized in this file; thread-safety is not provided here.

## Test/build signals
- Build signal is successful compilation with obstack support.
- Runtime signals include allocator reuse behavior and correct trimming/freeing under memory-pressure tests.
