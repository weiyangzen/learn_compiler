# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-79.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR tree-optimization/99475 - bogus -Warray-bounds accessing an array element of empty structs

## Important APIs/Data Structures
- Functions under test: access_sa3, access_sa3_ptr, access_sa2_3_ptr, access_sa3_4_5_ptr, access_vla3, access_vla3_ptr, access_vla2_3_ptr, access_vla3_4_5_ptr.
- Data structures: struct S.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 8 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=8; bogus=18).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: struct S sa3[3]; struct S sa2_3[2][3]; struct S sa3_4_5[3][4][5].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: warning=8, bogus=18.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
