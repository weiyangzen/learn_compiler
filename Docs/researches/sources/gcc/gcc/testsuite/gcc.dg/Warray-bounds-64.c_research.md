# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-64.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR c/50584 - No warning for passing small array to C99 static array declarator Verify that out-of-bounds accesses to array arguments are diagnosed, both to ordinary array parameters with constant bounds and to array parameters declared static. This is the converse of what PR 50584 asks for.

## Important APIs/Data Structures
- Functions under test: fca1, fcas1, fca2, fcas2, fca3, fcas3, fca1_1.
- Macros driving the scenario: NOIPA, T.
- Attributes in play: noipa.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 7 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=7).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Inlining attributes are part of the scenario because many regressions here are about whether warning context survives IPA or inlining decisions.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -Warray-parameter -Wno-vla-parameter.
- Diagnostic expectations present: warning=7.
