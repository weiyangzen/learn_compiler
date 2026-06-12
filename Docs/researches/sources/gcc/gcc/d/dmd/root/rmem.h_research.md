# Research: sources/gcc/gcc/d/dmd/root/rmem.h

## Purpose
Declares the front-end memory utility wrapper used for allocation, deallocation, duplication, and optional GC-range coordination.

## Important APIs/data structures
`Mem` exposes `xstrdup`, `xfree`, `xmalloc`, `xcalloc`, `xrealloc`, `error`, GC state flag `_isGCEnabled`, and GC coordination helpers `isGCEnabled`, `disableGC`, `addRange`, and `removeRange`. `extern Mem mem` provides the shared allocator instance.

## Control flow
Containers and support utilities allocate through `mem`, optionally registering ranges when GC integration is enabled. Allocation failures route through `error`, centralizing fatal-memory behavior.

## Dependencies
Depends on `dcompat.h` for `d_size_t`.

## Integration points
`root/array.h` and `root/bitarray.h` use `mem` directly. Any front-end code choosing DMD-style allocation instead of standard C++ allocation passes through this wrapper.

## Risks
Memory ownership is manual, global, and shared. Mixing `mem` allocation with foreign deallocation or mishandling GC-enabled ranges can create hard-to-debug corruption or leaks.

## Test/build signals
Signals include stable allocation/free behavior for arrays and bitsets, and correct behavior when GC support is toggled.
