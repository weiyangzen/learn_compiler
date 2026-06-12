# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-isinf_sign-1.c

## Purpose
Checks that `__builtin_isinf_sign` folds to results equivalent to the generic combination of `__builtin_isinf` and `__builtin_signbit`, including in boolean contexts where the exact sign payload is no longer needed.

## Important APIs/Data Structures
`foo(float f, double d, long double ld)` contains all checks. It compares `__builtin_isinf_sign(x)` against a manually spelled `isinf ? (signbit ? -1 : 1) : 0` expression, then separately tests conversions to `_Bool`, `!= 0`, and ternary-condition use.

## Control Flow
`main` calls `foo(1, 2, 3)`, so runtime values are finite. The interesting part is compile-time simplification: every `if (...) link_error(__LINE__)` should disappear because the inputs are known non-infinite values and the identities are algebraically equivalent.

## Dependencies
The file depends on `__builtin_isinf_sign`, `__builtin_isinf`, `__builtin_signbit`, and the external unresolved `link_error` oracle.

## Integration Points
This is an optimizer regression around builtin folding and canonicalization. It ensures the specialized `isinf_sign` builtin can participate in generic simplifications without changing meaning in scalar or boolean form.

## Risks
The runtime call uses only finite arguments, so the main coverage is folding logic rather than dynamic infinity classification. A bug specific to actual infinite inputs could still require a separate runtime-oriented test.

## Test/Build Signals
`dg-do link` means success is determined by whether all `link_error` references are optimized away. The `__OPTIMIZE__` guard marks the boolean-context folds as optimization-dependent.
