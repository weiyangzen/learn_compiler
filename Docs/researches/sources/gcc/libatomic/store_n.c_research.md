# Research: sources/gcc/libatomic/store_n.c
## Purpose
- Implements the sized `__atomic_store_n` runtime entry points for scalar atomic stores.

## Important APIs/Data Structures
- Exports per-size `SIZE(libat_store)` functions using `UTYPE *` and a new scalar value.
- Uses direct `__atomic_store_n`, exact-size or word-size CAS loops, and the protection fallback from `libatomic_i.h`.

## Control Flow
- Uses the direct builtin when exact-size atomic load/store support exists, mapping acq-rel special-cases to `__ATOMIC_RELEASE` because stores cannot be acquire operations.
- Otherwise loops on compare-exchange to replace the observed old value with the new value, either on the exact object or on a covering word for narrow objects.
- If CAS is unavailable, stores under the generic protection primitive with sequence barriers.

## Dependencies
- Depends on `libatomic_i.h`, host CAS helpers, barrier helpers, and protection hooks.

## Integration Points
- Serves as the sized backend for public store entry points and as the exact-size helper called by `gstore.c`.

## Risks
- The subword CAS path modifies a covering word and must preserve adjacent bytes.
- Barrier placement is external to the CAS loop, so host-specific fence policy must be correct for the requested memory order.
- Lock/protection fallback may be a major performance downgrade on weakly supported targets.

## Test/Build Signals
- Covered by `atomic-store-[1-5].c` and by generic aggregate store tests.
- Path availability follows `HAVE_ATOMIC_LDST_*`, `HAVE_ATOMIC_CAS_*`, and target protection configuration.
