# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-convert-3.c

## Purpose
Checks the inverse shape of the conversion problem: integer-returning math builtins should map to narrower FP argument variants when the input is already representable in the smaller type.

## Important APIs/Data Structures
`PROTOTYPE1_RET` declares integer-returning builtin families. `INNER_CAST1` compares calls such as `__builtin_lceil((double)f1)` and `__builtin_lceill(f1)` against their narrower equivalents, covering `lceil`, `lfloor`, `lrint`, `llrint`, `lround`, and `llround`.

## Control Flow
`test(double d1, float f1)` expands the macro set under `__OPTIMIZE__` and `HAVE_C99_RUNTIME`. `main` invokes `test(1, 2)` so the functions are referenced, but again the unresolved `link_failure_*` symbols create the actual link-time oracle.

## Dependencies
The test depends on `../builtins-config.h`, `-ffast-math`, C99 runtime support, and size comparisons between `float`, `double`, and `long double`.

## Integration Points
This file exercises GCC’s argument-type-sensitive builtin selection for integer-returning math functions. It complements `builtin-convert-1.c` and `builtin-convert-2.c` by checking a different part of the conversion lattice.

## Risks
The test relies on exact semantic equivalence across precisions for the chosen inputs. If target-specific ABI or excess-precision rules differ, this kind of narrowing optimization can be easy to get wrong.

## Test/Build Signals
`dg-do link` uses unresolved `link_failure_*` functions as the optimization oracle. If GCC fails to prove the transformations, those references remain and the link fails.
