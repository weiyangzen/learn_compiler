# Research: sources/gcc/gcc/range.cc

## Purpose
`range.cc` provides small utility constructors for common integer sign-based ranges. It currently defines helpers for the positive and negative subsets of a type, giving other range analysis code simple canonical ranges without duplicating type-precision and signedness logic.

## Important APIs/Data Structures
- `int_range<2> range_positives(tree type)`: returns `[0, max]` for the given integral type.
- `int_range<2> range_negatives(tree type)`: returns `[min, -1]` for signed types and an undefined range for unsigned types.
- Uses `TYPE_PRECISION(type)` and `TYPE_SIGN(type)` to derive bounds.
- Uses `wi::zero`, `wi::max_value`, `wi::min_value`, and `wi::minus_one` to build the wide-int boundaries.

## Control Flow
- `range_positives` reads the type precision and signedness, then constructs and returns an `int_range<2>` directly.
- `range_negatives` branches on signedness:
  - unsigned types produce `set_undefined()`
  - signed types produce a concrete range from the type minimum to `-1`
- There is no caching or global state; both functions are pure helpers over the provided `tree type`.

## Dependencies
- GCC type and IR infrastructure: `tree.h`, `gimple.h`, `ssa.h`.
- Range definitions from `range.h`.
- Constant/value helpers from `fold-const.h` and wide-int facilities used transitively by the range type API.

## Integration Points
- These helpers are intended for callers in range propagation or fold logic that need a canonical positive or negative domain for a specific integral type.
- `range.h` inlines the boolean range helpers, while this `.cc` file provides the non-inline sign-partition helpers.
- Because the functions return `int_range<2>`, they integrate directly with other GCC range algorithms that work on `irange`-compatible types.

## Risks
- The unsigned behavior in `range_negatives` is intentionally “no negative values” encoded as undefined; callers must treat undefined correctly and not confuse it with varying.
- The file is tiny, so semantic mistakes here would have wide impact wherever sign-based seed ranges are used.
- The helpers assume the provided `tree type` is appropriate for integer range construction; misuse with incompatible types would rely on downstream assertions or undefined behavior in range code.

## Test/Build Signals
- No dedicated tests are present in this file.
- Build signals are mainly compile-time: these functions are simple and tightly typed, so incompatible API changes elsewhere in range classes or `tree` helpers would surface quickly.
- Runtime/optimization regressions would likely appear through GCC VRP/ranger tests that depend on positive/negative range seeds.
