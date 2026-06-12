# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-65.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/84051 - missing -Warray-bounds on an out-of-bounds access via an array pointer

## Important APIs/Data Structures
- Functions under test: test_a1_cst, test_a2_cst, test_a2_var, test_s5_7.
- Data structures: struct S.
- Macros driving the scenario: T.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 4 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=62; message=1).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -ftrack-macro-expansion=0.
- Diagnostic expectations present: warning=62, message=1.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
