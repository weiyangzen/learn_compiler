# Research: sources/gcc/libatomic/config/rtems/lock.c

## Purpose
Exposes RTEMS-provided range-locking primitives as libatomic’s `libat_lock_n` and `libat_unlock_n` APIs.

## Important APIs/Data Structures
- `libat_lock_n(void *ptr, size_t n)` delegates to `_Libatomic_Lock_n`.
- `libat_unlock_n(void *ptr, size_t n)` delegates to `_Libatomic_Unlock_n`.
- The file contains no local lock data structure; RTEMS owns the implementation behind these calls.

## Control Flow
Both functions are one-line wrappers. There is no local branching, hashing, or locking policy in this file.

## Dependencies
- `libatomic_i.h`.
- RTEMS-provided `_Libatomic_Lock_n` and `_Libatomic_Unlock_n`.

## Integration Points
These wrappers satisfy the generic libatomic expectation that a target may provide explicit range-lock APIs in addition to `protect_start`/`protect_end`. On RTEMS the actual synchronization policy lives below libatomic in the RTEMS machine layer.

## Risks
Because the file is only a thin adapter, almost all correctness risk is pushed into RTEMS. The main local risk is interface drift: if RTEMS changes the `_Libatomic_*` ABI, this wrapper would still compile only if the header matched, but semantics could differ unexpectedly.

## Test/Build Signals
Link success against RTEMS is the primary build signal. Runtime tests should ensure multi-byte fallback atomics using the `*_n` locking path behave correctly across overlapping memory ranges.
