# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-85.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/101601 - [12 Regression] -Warray-bounds triggers error: arrays of functions are not meaningful

## Important APIs/Data Structures
- Functions under test: test_funptr, test_funptr_array.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 2 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=2; message=2).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: Fvv* pf; Fii_* pfa[3].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: warning=2, message=2.
