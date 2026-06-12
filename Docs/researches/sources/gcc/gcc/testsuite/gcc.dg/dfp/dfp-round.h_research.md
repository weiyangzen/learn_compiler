# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/dfp-round.h

## Purpose
Shared rounding-mode abstraction for decimal floating-point tests, mapping named decimal modes onto the target's `__dfp_*` hooks.

## Important APIs/Data Structures
- Macros: FE_DEC_TONEAREST, FE_DEC_DOWNWARD, FE_DEC_UPWARD, FE_DEC_TOWARDZERO, FE_DEC_TONEARESTFROMZERO, DFP_SETROUND, and 1 more

## Control Flow
No standalone runtime path. Consumers include the header and then drive its macros or typedefs from their own compile-time or runtime assertions.

## Dependencies
- In-manifest consumers: sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round-thread.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round.c.

## Integration Points
- Provides reusable test infrastructure to sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round-thread.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/convert-dfp-round.c.

## Risks
- Consumer tests can misdiagnose compiler behavior if these helper macros or typedef aliases stop matching the intended contract.
- Because the header is reused, a subtle change here can create broad false positives or false negatives across several tests.

## Test/Build Signals
- Header-only support artifact; correctness is observed indirectly through consumer tests.
