# Research: sources/gcc/libatomic/gcas.c
## Purpose
- Implements the generic-size `__atomic_compare_exchange` runtime entry point for arbitrary object sizes and alignments.

## Important APIs/Data Structures
- Exports `libat_compare_exchange(size_t n, void *mptr, void *eptr, void *dptr, int smodel, int fmodel)`.
- Uses `union max_size_u`, `EXACT`/`LARGER` selection macros, `local_compare_exchange_N`, `__atomic_compare_exchange_n`, `memcmp`, `memcpy`, `libat_lock_n`, and `libat_unlock_n`.

## Control Flow
- For exact 1/2/4/8/16-byte aligned objects, dispatches to the per-size implementation or optionally inlines a seq-cst builtin CAS.
- For intermediate sizes that fit within a larger aligned atomic word, loads the covering word, compares the target byte range with `eptr`, patches in `dptr`, and retries with CAS until success or mismatch.
- Otherwise acquires the generic lock, compares bytewise, copies either the desired value into memory or the observed memory into `eptr`, then releases the lock with success- or failure-order barriers.

## Dependencies
- Depends on `libatomic_i.h` for sizing metadata, aliasing, barriers, and the declarations of per-size helpers.
- Depends on host CAS support and the generic lock implementation for non-lock-free sizes.

## Integration Points
- This is the library backend for generic `__atomic_compare_exchange`.
- It bridges the sized scalar implementations with arbitrary-size callers, including structs and misaligned storage.

## Risks
- The intermediate-size path is subtle: incorrect `r`/`a` calculations or stale `eptr` updates would corrupt memory or break compare-exchange failure semantics.
- Success and failure memory orders are handled differently; a barrier bug here changes visible synchronization guarantees.
- The lock-based fallback is correct but may serialize large or misaligned objects heavily.

## Test/Build Signals
- Directly exercised by `atomic-generic.c`, `generic-2.c`, and the generic half of `atomic-compare-exchange-[1-5].c`.
- Compile-time feature probes decide whether exact and larger CAS paths are available or whether the lock fallback dominates.
