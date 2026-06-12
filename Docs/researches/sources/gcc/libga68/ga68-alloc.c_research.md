# Research: sources/gcc/libga68/ga68-alloc.c

## Purpose
This file centralizes heap allocation for the Algol 68 runtime and optionally switches the allocator over to Boehm GC-backed allocation when `LIBGA68_WITH_GC` is enabled.

## Important APIs/Data Structures
The main APIs are `_libga68_init_heap`, `_libga68_malloc`, `_libga68_malloc_leaf`, `_libga68_realloc`, `_libga68_realloc_unchecked`, `_libga68_malloc_internal`, `_libga68_realloc_internal`, and `_libga68_free_internal`. The distinction between public runtime allocation and `*_internal` helpers matters because UTF conversion code frees internal buffers explicitly while GC-managed allocations are generally not freed.

## Control Flow
The file has two compile-time branches. In the GC-enabled branch, `_libga68_init_heap` calls `GC_INIT` once, public allocation uses `GC_MALLOC` or `GC_MALLOC_ATOMIC`, and reallocation uses `GC_REALLOC`; all checked entry points abort on allocation failure. In the non-GC branch, the same public API forwards to `malloc`/`realloc`, while `_libga68_init_heap` becomes a no-op.

## Dependencies
It depends on declarations in `ga68.h`, on `_libga68_abort` for fatal OOM handling, and optionally on `<gc/gc.h>` when `LIBGA68_WITH_GC` is set by configuration.

## Integration Points
Every runtime subsystem that needs storage uses this layer, including `ga68-unistr.c` and `ga68-posix.c`. `libga68.c` calls `_libga68_init_heap` before transferring control to `__algol68_main`, so the chosen heap backend is initialized before user code runs.

## Risks
The mixed ownership model is subtle: some buffers are explicitly freed with `_libga68_free_internal`, while GC-backed public allocations are intentionally not. Any caller that assumes `realloc(ptr, 0)` semantics or exact libc allocator behavior may be surprised when GC mode is enabled.

## Test/Build Signals
A non-GC build should link without `-lgc`; a GC-enabled build should compile the `<gc/gc.h>` branch and initialize the collector once at startup. Useful signals are successful conversion buffer growth in `ga68-unistr.c` and immediate process abort on forced allocation failure.
