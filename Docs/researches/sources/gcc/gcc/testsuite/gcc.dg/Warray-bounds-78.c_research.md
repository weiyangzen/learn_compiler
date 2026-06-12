# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-78.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR tree-optimization/99475 - bogus -Warray-bounds accessing an array element of empty structs

## Important APIs/Data Structures
- Functions under test: access_sa3, access_sa3_ptr, access_sa2_3_ptr, access_sa3_4_5_ptr, access_vla3, access_vla3_ptr, access_vla2_3_ptr, access_vla3_4_5_ptr.
- Data structures: struct S, struct has.
- Macros driving the scenario: NOIPA.
- Attributes in play: noipa.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 8 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=32).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: struct S sa3[3]; struct S sa2_3[2][3]; struct S sa3_4_5[3][4][5].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Inlining attributes are part of the scenario because many regressions here are about whether warning context survives IPA or inlining decisions.
- `dg-prune-output` is used to strip unrelated diagnostics so the expected warnings remain stable.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Wno-strict-aliasing.
- Diagnostic expectations present: warning=32.
- Extra harness controls: prune-output empty struct has size 0 in C.
