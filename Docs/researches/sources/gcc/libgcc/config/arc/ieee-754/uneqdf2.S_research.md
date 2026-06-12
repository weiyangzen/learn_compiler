# Research: sources/gcc/libgcc/config/arc/ieee-754/uneqdf2.S

## Purpose
Implements `__uneqdf2`, the unordered-or-equal predicate helper for double-precision ARC soft-float code. It reports true when operands compare equal or when either operand is NaN.

## Important APIs/Data Structures
Exports hidden function `__uneqdf2` and uses `DBL0*`/`DBL1*` aliases from `arc-ieee-754.h`. The observable result is again encoded through the zero flag.

## Control Flow
The function first checks for raw equality of both words and returns immediately if so. If not equal, it tests for the special `+0`/`-0` equivalence case and then checks NaN patterns by masking against `0x7ff80000`, returning equality semantics for unordered inputs.

## Dependencies
Includes `arc-ieee-754.h` and shares NaN classification conventions with `eqdf2.S` and `orddf2.S`. It depends on callers reading flags rather than a scalar return.

## Integration Points
Included from `lib1funcs.S` as the helper behind GCC predicates equivalent to `unordered || equal` for doubles. It complements `orddf2.S` and `eqdf2.S`.

## Risks
The combination of raw equality, signed-zero equivalence, and unordered-true semantics is compact but subtle. Because NaN handling is partly encoded through a literal quiet-NaN mask, alternate NaN encodings need careful review.

## Test/Build Signals
The debug block compares against a combination of `__eqdf2_c` and `__unorddf2_c`. Regression tests should include equal values, `+0/-0`, unequal normals, and NaNs in either operand.
