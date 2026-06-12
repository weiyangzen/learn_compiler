# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-57.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/92323 - bogus -Warray-bounds after unrolling despite __builtin_unreachable

## Important APIs/Data Structures
- Functions under test: f_O2, g_O2, f_O3, g_O3.
- Data structures: struct S, struct T.
- Pragmas: GCC optimize "2"; GCC optimize "3".
- Builtins referenced directly: __builtin_unreachable.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 4 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (bogus=2).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: bogus=2.
