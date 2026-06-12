# Research: sources/gcc/libatomic/gexch.c
## Purpose
- Implements the generic-size `__atomic_exchange` runtime entry point for arbitrary object sizes and alignments.

## Important APIs/Data Structures
- Exports `libat_exchange(size_t n, void *mptr, void *vptr, void *rptr, int smodel)`.
- Uses `union max_size_u`, exact-size dispatch macros, CAS-assisted larger-object patching, and the helper `libat_exchange_large_inplace` for overlapping buffers.

## Control Flow
- For aligned 1/2/4/8/16-byte objects, routes directly to the sized exchange implementation or optionally an inlined seq-cst builtin exchange.
- For intermediate sizes fitting inside a larger aligned word, copies the larger word, patches in the new subrange, retries with CAS, then copies the old byte range into `rptr`.
- For other cases, locks the object, performs either separate source/result copies or an in-place block swap when `vptr == rptr`, then unlocks.

## Dependencies
- Depends on `libatomic_i.h`, the sized `local_exchange_N` and compare-exchange helpers, `memcpy`, and the generic lock functions.

## Integration Points
- Backs the generic `__atomic_exchange` builtin/runtime symbol.
- Reuses the same size and alignment classification strategy as the generic load/store/CAS implementations.

## Risks
- The in-place large exchange helper must handle overlap safely; a broken chunked swap would corrupt the caller's replacement buffer.
- The larger-word CAS path reads and patches surrounding bytes, so offset calculations are security- and correctness-sensitive.
- Lock fallback can become a performance hotspot for misaligned or larger-than-16-byte exchanges.

## Test/Build Signals
- Covered by `atomic-generic.c`, `generic-2.c`, and the generic sections of `atomic-exchange-[1-5].c`.
- Exact builtin inlining is compiled only when optimization and target probe conditions allow it.
