# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-3.c

## Purpose
Test to verify that the call below with the out-of-bounds offset doesn't trigger an internal assertion and is diagnosed. This GCC C testsuite file targets the `Wrestrict-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void test_no_ice (int *d, __PTRDIFF_TYPE__ i, __SIZE_TYPE__ n)`.
- Preprocessor surface: `#define DIFF_MAX   __PTRDIFF_MAX__`.
- Compiler builtins under test: `__builtin_strncpy`.

## Control Flow
Top-level control flow is carried by `test_no_ice`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
