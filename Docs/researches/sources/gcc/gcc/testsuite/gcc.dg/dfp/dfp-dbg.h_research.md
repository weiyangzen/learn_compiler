# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/dfp-dbg.h

## Purpose
Shared helper header that normalizes failure handling for decimal-floating tests, with verbose and abort-only modes.

## Important APIs/Data Structures
- Macros: EXTERN, FAILURE, FINISH
- Builtins/hooks: __builtin_abort

## Control Flow
No standalone runtime path. Consumers include the header and then drive its macros or typedefs from their own compile-time or runtime assertions.

## Dependencies
- In-manifest consumers: sources/gcc/gcc/testsuite/gcc.dg/dfp/constants-pedantic.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-complex.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/decfloat-constants.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-check.h, sources/gcc/gcc/testsuite/gcc.dg/dfp/pr41049.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/union-init.c.

## Integration Points
- Provides reusable test infrastructure to sources/gcc/gcc/testsuite/gcc.dg/dfp/constants-pedantic.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-complex.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/decfloat-constants.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-check.h, sources/gcc/gcc/testsuite/gcc.dg/dfp/pr41049.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/union-init.c.

## Risks
- Consumer tests can misdiagnose compiler behavior if these helper macros or typedef aliases stop matching the intended contract.
- Because the header is reused, a subtle change here can create broad false positives or false negatives across several tests.

## Test/Build Signals
- Header-only support artifact; correctness is observed indirectly through consumer tests.
