# Research: sources/gcc/libatomic/tas_n.c
## Purpose
- Implements the sized `__atomic_test_and_set` runtime entry points.

## Important APIs/Data Structures
- Exports per-size `SIZE(libat_test_and_set)` functions returning `bool`.
- Uses `__atomic_test_and_set`, word-sized CAS, `__GCC_ATOMIC_TEST_AND_SET_TRUEVAL`, and the protection fallback.

## Control Flow
- Uses the direct builtin when the target supports test-and-set for that width.
- Otherwise, for sizes up to the machine word, sets the appropriate subword bit pattern through a word-sized CAS loop and returns whether the previous slot was nonzero.
- If the size is exactly one byte and no CAS path exists, it performs a protected load/store fallback; larger unsupported sizes redirect to the 1-byte implementation.

## Dependencies
- Depends on `libatomic_i.h`, CAS availability from host configuration, and the target protection primitive.

## Integration Points
- Backs the test-and-set symbols used by C/C++ atomic flag style operations at the runtime layer.
- The final redirection to `libat_test_and_set_1` makes 1-byte semantics the universal fallback.

## Risks
- The fallback-to-1-byte rule for larger unsupported sizes is a strong assumption and only makes sense because test-and-set is effectively boolean.
- The word-CAS path is sensitive to the representation of `__GCC_ATOMIC_TEST_AND_SET_TRUEVAL`.

## Test/Build Signals
- Controlled by `HAVE_ATOMIC_TAS_*` and CAS capability probes.
- No listed standalone `test_and_set` file is present in this work item, so coverage is indirect through linked atomic consumers and general build success.
