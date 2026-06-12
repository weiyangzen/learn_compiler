# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-36.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR tree-optimization/84053] missing -Warray-bounds accessing a local array across inlined function boundaries

## Important APIs/Data Structures
- Functions under test: deref, deref_3_plus, deref_a.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 3 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=1).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: warning=1.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
