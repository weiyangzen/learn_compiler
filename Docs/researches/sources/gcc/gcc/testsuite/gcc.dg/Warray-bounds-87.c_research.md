# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-87.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/101671 - pr83510 fails with -Os because threader confuses -Warray-bounds

## Important APIs/Data Structures
- Functions under test: g, test_g, h, test_h.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 4 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (bogus=1).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: int f (void); void sink (unsigned int).
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Os -Wall.
- Diagnostic expectations present: bogus=1.
