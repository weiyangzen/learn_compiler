# Research: sources/gcc/libatomic/glfree.c
## Purpose
- Answers whether a generic atomic access of a given size and address can be treated as lock-free by libatomic's policy.

## Important APIs/Data Structures
- Exports `libat_is_lock_free(size_t n, void *ptr)`.
- Uses compile-time capability macros such as `HAVE_INT_N`, `MAYBE_HAVE_ATOMIC_CAS_N`, `FAST_ATOMIC_LDST_N`, and the builtin `__atomic_always_lock_free`.

## Control Flow
- For aligned power-of-two sizes up to 16 bytes, first checks exact-size lock-freedom and then falls back to a fast-load/store plus CAS capability test.
- For odd sizes that can fit completely inside a larger aligned word, checks whether the covering word size has fast load/store plus maybe-CAS support.
- Returns false otherwise; there is no runtime lock acquisition or probing.

## Dependencies
- Depends on `libatomic_i.h` for the size taxonomy and feature macros emitted by configuration.

## Integration Points
- Provides the backend for `__atomic_is_lock_free`-style queries in the runtime library.
- Encodes a stricter notion of lock-free than mere forward progress: it prefers answers that also imply reasonably fast implementation paths.

## Risks
- The function intentionally returns conservative false negatives, which can surprise callers expecting any CAS-based implementation to count as lock-free.
- A bad configure probe can misreport lock-freedom and steer users or compiler decisions toward worse code generation.

## Test/Build Signals
- There is no direct listed test for this function, though `generic-2.c` declares it and the generic runtime depends on the same capability matrix.
- Build-time `FAST_ATOMIC_LDST_*` and `MAYBE_HAVE_ATOMIC_CAS_*` values dominate its answers.
