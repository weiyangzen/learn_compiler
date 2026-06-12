# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-92.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/103215 - bogus -Warray-bounds with two pointers with different offsets each Test for accesses into distinct arrays through pointers with different offsets each. If/when -Warray-bounds is enhanced to issue "maybe" kinds of warnings some of the accesses here will trigger those and will need updating.

## Important APIs/Data Structures
- Functions under test: a4_p1_a8_p3, a4_p1_a8_p5, a4_p1_a8_p7, mp_1_a4_p1_a8_p7, mp1_a4_p1_a8_p5, mp1_a4_p1_a8_p4.
- Macros driving the scenario: NOIPA, A.
- Attributes in play: noipa.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 6 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=32).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: int a4[4], a8[8].
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Inlining attributes are part of the scenario because many regressions here are about whether warning context survives IPA or inlining decisions.

## Risks
- The file already records known instability through `xfail` expectations, so behavior is not fully uniform across targets or modes.
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -ftrack-macro-expansion=0.
- Diagnostic expectations present: warning=32.
- Some diagnostics are marked `xfail`, signaling accepted current failures rather than hard pass requirements.
