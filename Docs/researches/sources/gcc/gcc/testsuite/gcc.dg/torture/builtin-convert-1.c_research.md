# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-convert-1.c

## Purpose
Checks that GCC narrows math builtin calls to smaller floating-point variants when either the argument type or the outer cast makes that transformation semantics-preserving.

## Important APIs/Data Structures
`OUTER_CAST1` tests cases like `(float)__builtin_log(x)` becoming `logf`, while `INNER_CAST1` tests cases where the argument is already narrower and a wider builtin call should collapse to the narrow variant. `C99CODE` and `MAYBEC99` gate transformations that require C99-only entry points, using `builtins-config.h` and `HAVE_C99_RUNTIME`.

## Control Flow
`test(double d1, float f1, long double ld1)` expands the macros under `__OPTIMIZE__`, covering many scalar math families plus integer-returning round/trunc builtins. `main` does nothing beyond returning, because the link-only oracle is whether any `link_failure_*` reference survives.

## Dependencies
The file depends on `../builtins-config.h`, `-ffast-math`, C99 runtime availability, unresolved `link_failure_*` functions, and size relations among `float`, `double`, and `long double`.

## Integration Points
This regression exercises builtin-call canonicalization in the optimizer, especially the machinery that chooses narrower library or builtin variants. It also checks GCC’s awareness of when such rewrites are only legal if C99 entry points exist.

## Risks
The test is type- and ABI-sensitive because many checks are guarded by `sizeof` comparisons and runtime availability macros. It verifies transformation equivalence, not whether the transformed call is materially emitted in any particular RTL pattern.

## Test/Build Signals
`dg-do link` means success is judged by elimination of unresolved failure references. `dg-require-effective-target c99_runtime` ensures the target environment can support the C99-specific narrowing cases being asserted.
