# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-88.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/101977 - bogus -Warray-bounds on a negative index into a parameter in conditional with null

## Important APIs/Data Structures
- Functions under test: nowarn_p_0_0, nowarn_0_p_0, nowarn_0_0_p, nowarn_p_q_0, nowarn_p_0_q, nowarn_0_p_q, nowarn_p_q_r, nowarn_p_b1_0, nowarn_p_0_b1, nowarn_0_p_b1, nowarn_p_b1_b2, nowarn_b1_p_b2, ... .
- Data structures: struct A, struct B.
- Builtins referenced directly: __builtin_offsetof.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 17 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (bogus=6).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: struct B b1, b2, b3.
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall.
- Diagnostic expectations present: bogus=6.
