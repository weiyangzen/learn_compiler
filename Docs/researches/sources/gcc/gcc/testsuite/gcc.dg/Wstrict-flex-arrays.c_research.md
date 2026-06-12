# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstrict-flex-arrays.c

## Purpose
Test -Wstrict-flex-arrays. This GCC C testsuite file targets the `Wstrict-flex-arrays.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wstrict-flex-arrays -fstrict-flex-arrays=1" }`.

## Important APIs/Data Structures
- Functions: `void __attribute__((__noinline__)) stuff( struct trailing_array_1 *normal, struct trailing_array_2 *trailing_1, struct trailing_array_3 *trailing_0, struct trailing_array_4 *trailing_flex)`.
- Data structures: `struct trailing_array_1 { int a; int b; int c[4]; };`; `struct trailing_array_2 { int a; int b; int c[1]; };`; `struct trailing_array_3 { int a; int b; int c[0]; };`; `struct trailing_array_4 { int a; int b; int c[]; };`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `stuff`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wstrict-flex-arrays -fstrict-flex-arrays=1" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `trailing_1->c[2] = 2; /* { dg-bogus "should not be used as a flexible array member" }`; `trailing_0->c[1] = 1; /* { dg-bogus "should not be used as a flexible array member" }`; `trailing_flex->c[10] = 10; /* { dg-bogus "should not be used as a flexible array member" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wstrict-flex-arrays -fstrict-flex-arrays=1" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
