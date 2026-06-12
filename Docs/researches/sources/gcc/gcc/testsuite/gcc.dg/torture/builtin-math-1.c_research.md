# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-1.c

## Purpose
Provides a basic constant-folding smoke test for common scalar math builtins across float, double, and long double.

## Important APIs/Data Structures
`test(float f, double d, long double ld)` contains a flat list of direct comparisons for `sqrt`, `cbrt`, `exp`, `log`, `sin`, `cos`, `tan`, `atan`, and `pow` in the three standard precisions. `link_error` is the unresolved failure sink.

## Control Flow
`main` calls `test(3.0, 3.0F, 3.0L)`. Inside `test`, every builtin call is compared against an exact constant or a small range such as the approximations for `exp(1)` and `pi = 4*atan(1)`.

## Dependencies
The file depends on the normal math prototypes and the external `link_error` oracle. It skips `-O0`, signaling that optimization-time constant folding is the intended mechanism.

## Integration Points
This is one of the older scalar builtin-folding regressions. It targets the front-end/middle-end constant folder rather than any advanced transformation logic.

## Risks
The checks are intentionally simple and do not probe corner cases like signed zero, NaN, or infinity. They are useful as a broad smoke test but not as a complete semantic specification.

## Test/Build Signals
`dg-do link` means the link succeeds only if the compiler folds the guarded expressions enough to eliminate `link_error` references. The `-O0` skip confirms optimization is required.
