# Research: sources/gcc/libatomic/load_n.c
## Purpose
- Implements the sized `__atomic_load_n` runtime entry points for scalar atomic loads.

## Important APIs/Data Structures
- Exports per-size `SIZE(libat_load)` functions that operate on `UTYPE *`.
- Uses direct `__atomic_load_n`, exact-size or word-size CAS helpers, barriers, and the protection primitive fallback.

## Control Flow
- Uses the direct builtin when exact-size atomic load/store support exists, mapping acq-rel special-cases to `__ATOMIC_ACQUIRE` because loads cannot be release operations.
- Otherwise uses compare-exchange as a read primitive, either on the exact type or on a covering word for narrow objects, extracting the old value from the failed or successful expected argument.
- If no CAS path exists, surrounds a plain load with protection and sequence barriers.

## Dependencies
- Depends on `libatomic_i.h`, host CAS aliases, barrier helpers, and target protection hooks.

## Integration Points
- Provides the sized load backend used directly by public atomic load entry points and indirectly by `gload.c` for exact-size cases.

## Risks
- Using CAS as a load is subtle and depends on target compare-exchange semantics updating the expected value correctly.
- The covering-word path must compute byte extraction offsets exactly.
- Lock/protection fallback can be much slower than true hardware loads.

## Test/Build Signals
- Covered by `atomic-load-[1-5].c` and by the generic aggregate load tests.
- Compile-time path selection depends on `HAVE_ATOMIC_LDST_*` and CAS probe results.
