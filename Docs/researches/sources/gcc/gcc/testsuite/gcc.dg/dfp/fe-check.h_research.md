# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-check.h

## Purpose
Macro toolkit for exception-oriented decimal floating-point tests; it packages operation execution, flag clearing, and flag verification.

## Important APIs/Data Structures
- Macros: FAILURE, SUCCESS, CHECKFLAG, BINOP, CONVERT
- Builtins/hooks: __builtin_abort

## Control Flow
No standalone runtime path. Consumers include the header and then drive its macros or typedefs from their own compile-time or runtime assertions.

## Dependencies
- Includes: dfp-dbg.h, dfp-except.h, stdio.h.
- In-manifest consumers: sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-binop.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-1.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-2.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-3.c.

## Integration Points
- Provides reusable test infrastructure to sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-binop.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-1.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-2.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/fe-convert-3.c.

## Risks
- Consumer tests can misdiagnose compiler behavior if these helper macros or typedef aliases stop matching the intended contract.
- Because the header is reused, a subtle change here can create broad false positives or false negatives across several tests.

## Test/Build Signals
- Header-only support artifact; correctness is observed indirectly through consumer tests.
