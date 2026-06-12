# Research: sources/gcc/libatomic/gload.c
## Purpose
- Implements the generic-size `__atomic_load` runtime entry point for arbitrary object sizes and alignments.

## Important APIs/Data Structures
- Exports `libat_load(size_t n, void *mptr, void *rptr, int smodel)`.
- Uses `union max_size_u`, `local_load_N`, optional direct `__atomic_load_n`, and generic lock helpers.

## Control Flow
- For aligned 1/2/4/8/16-byte objects, either inlines a seq-cst load or delegates to the sized load function for the requested memory order.
- For sizes fitting within a larger aligned atomic word, loads the covering word and copies only the requested byte range into `rptr`.
- Falls back to lock, `memcpy`, and unlock for larger or awkwardly aligned objects.

## Dependencies
- Depends on `libatomic_i.h`, sized load entry points, `memcpy`, and the generic lock implementation.

## Integration Points
- Serves as the runtime backend for generic `__atomic_load`.
- Cooperates with `load_n.c` for exact-size cases and with tests that intentionally access odd sizes and offsets.

## Risks
- Correctness hinges on byte-range extraction from the covering larger word.
- The lock fallback ensures correctness but changes scalability and latency characteristics for larger aggregates.
- Fast inline seq-cst loads are compiled only when relaxed special-casing is disabled, so behavior shifts with build flags.

## Test/Build Signals
- Exercised by `atomic-generic.c`, `generic-2.c`, and indirectly by the generic portion of the load tests.
- Which branch compiles depends on `HAVE_ATOMIC_LDST_*` and optimization settings.
