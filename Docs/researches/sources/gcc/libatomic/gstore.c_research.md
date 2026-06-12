# Research: sources/gcc/libatomic/gstore.c
## Purpose
- Implements the generic-size `__atomic_store` runtime entry point for arbitrary object sizes and alignments.

## Important APIs/Data Structures
- Exports `libat_store(size_t n, void *mptr, void *vptr, int smodel)`.
- Uses exact-size dispatch, larger-word CAS patching with `union max_size_u`, and the generic lock helpers.

## Control Flow
- For aligned 1/2/4/8/16-byte objects, either inlines a seq-cst store or delegates to the sized store function.
- For intermediate sizes fitting inside a larger aligned atomic word, copies the covering word, patches the target byte span, and retries with CAS until success.
- Otherwise locks the destination, copies bytes from `vptr` into `mptr`, and unlocks with sequence-consistency barriers as needed.

## Dependencies
- Depends on `libatomic_i.h`, `local_store_N`, compare-exchange availability, `memcpy`, and generic locking.

## Integration Points
- Backs generic `__atomic_store`.
- Shares the same size/alignment decomposition used by the generic load, exchange, and compare-exchange implementations.

## Risks
- The larger-word CAS path relies on an initial non-atomic covering load that is later validated by CAS; this is correct but subtle.
- Memory-order barriers are external to the actual byte patching, so a mismatch between barriers and CAS semantics can weaken ordering.
- Lock fallback can dominate on large structs or misaligned storage.

## Test/Build Signals
- Covered by `atomic-generic.c`, `generic-2.c`, and the generic sections of `atomic-store-[1-5].c`.
- Uses configure-generated CAS and load/store capability macros to decide which paths compile.
