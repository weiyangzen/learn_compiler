# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/dfp-except.h

## Purpose
Thin portability wrapper around decimal floating-point exception helpers so tests can clear and query fenv state through uniform macros.

## Important APIs/Data Structures
- Macros: DFP_CLEAR_EXCEPT, DFP_TEST_EXCEPT

## Control Flow
No standalone runtime path. Consumers include the header and then drive its macros or typedefs from their own compile-time or runtime assertions.

## Dependencies
- Includes: fenv.h.
- In-manifest consumers: sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-check.h.

## Integration Points
- Provides reusable test infrastructure to sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-check.h.

## Risks
- Consumer tests can misdiagnose compiler behavior if these helper macros or typedef aliases stop matching the intended contract.
- Because the header is reused, a subtle change here can create broad false positives or false negatives across several tests.

## Test/Build Signals
- Header-only support artifact; correctness is observed indirectly through consumer tests.
