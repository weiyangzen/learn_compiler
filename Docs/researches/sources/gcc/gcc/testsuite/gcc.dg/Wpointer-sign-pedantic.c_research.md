# Research: sources/gcc/gcc/testsuite/gcc.dg/Wpointer-sign-pedantic.c

## Purpose
This is from PR c/25892.  See Wpointer-sign.c for more details. This GCC C testsuite file targets the `Wpointer-sign-pedantic.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-pedantic" }`.

## Important APIs/Data Structures
- Functions: `void bar(long* lp)`.
- External declarations: `void foo(unsigned long* ulp);`.

## Control Flow
Top-level control flow is carried by `bar`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Compiler mode: `{ dg-options "-pedantic" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `void foo(unsigned long* ulp);/* { dg-message "note: expected '\[^'\n\]*' but argument is of type '\[^'\n\]*'" "note: expected" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Build flags: `{ dg-options "-pedantic" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
