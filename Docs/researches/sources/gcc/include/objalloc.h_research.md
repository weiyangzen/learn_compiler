# Research: sources/gcc/include/objalloc.h

## Purpose
This header declares a lightweight object allocator built around chunked allocation and stack-like rollback. It is presented as a specialization of obstacks for callers that allocate many blocks, rarely free individual ones, and want allocation failures reported instead of hidden.

## Important APIs/data structures
- `struct objalloc`: the allocator state, containing `current_ptr`, `current_space`, and a `chunks` chain. Comments explicitly say callers should not manipulate fields directly except through macros.
- `objalloc_create()`: constructs a new allocator and returns `NULL` on `malloc` failure.
- `_objalloc_alloc(struct objalloc *, unsigned long)`: low-level allocation routine.
- `objalloc_alloc(o, l)`: GCC-only fast-path macro that aligns size, handles zero-length requests by promoting them to one byte, and carves space from the current chunk before falling back to `_objalloc_alloc`.
- `objalloc_free(struct objalloc *)`: frees the whole allocator.
- `objalloc_free_block(struct objalloc *, void *)`: rewinds to a previously allocated block, implicitly freeing newer allocations too.
- Alignment helpers:
  - `struct objalloc_align`
  - `OBJALLOC_ALIGN`
  - fallback `offsetof` definition

## Control flow
Typical use is create, allocate repeatedly, optionally rewind to an older block, then free the allocator. The macro `objalloc_alloc` is the key control-flow element in the header: it computes an aligned length, uses the current chunk if space remains, updates `current_ptr` and `current_space` in place, and otherwise dispatches to `_objalloc_alloc`. On non-GCC compilers the public allocation macro becomes a direct call to `_objalloc_alloc`, trading speed for portability and single evaluation safety.

## Dependencies
- `ansidecl.h` for portability definitions.
- `<stddef.h>` when available for `offsetof`.
- A `malloc`-backed implementation in a corresponding source file, as the comments state that these routines are always built on top of `malloc`.
- Optional GCC statement-expression support for the optimized `objalloc_alloc` macro path.

## Integration points
This allocator is useful in compiler and linker subsystems that build temporary graphs, symbol data, or parse products with bulk teardown semantics. The rollback API makes it fit parsers or speculative builders that want coarse checkpointing without full general-purpose free lists. Because allocation failure is reported back to the caller, it integrates better with code that wants explicit error handling than with code expecting xmalloc-style fatal behavior.

## Risks
- `objalloc_free_block` has stack-discipline semantics; freeing an older block implicitly invalidates all later allocations, which is easy to misuse.
- The public struct definition exposes internal fields for macro performance, so accidental field poking by callers is possible despite the warning not to do it.
- The GCC-only macro uses statement expressions and depends on single-threaded unsynchronized mutation of allocator state.
- Zero-byte allocation requests are silently converted into one-byte allocations, which is pragmatic but can hide logic errors.

## Test/build signals
Compilation on GCC-like compilers exercises the statement-expression fast path, while non-GCC builds automatically validate the fallback API path. The custom `offsetof` fallback and alignment macro provide additional portability signals for older hosts. There are no inline tests, so the main runtime signals are allocator clients that stress alignment, rewind behavior, and out-of-memory handling.
