# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-mismatch-6.c

## Purpose
This GCC C testsuite file targets the `Wreturn-mismatch-6.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-error`, `dg-bogus`, not with runtime checks. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=c90 -pedantic-errors -Wreturn-type" }`.

## Important APIs/Data Structures
- Functions: `int f2 (void)`; `static __inline__ int f3 (void)`; `void f4 (void)`; `void f5 (void)`; `int f6 (void)`; `int f7 (void)`.
- External declarations: `void f1 (void);`.

## Control Flow
Top-level control flow is carried by `f2`, `f3`, `f4`, `f5`, `f6`, `f7`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=c90 -pedantic-errors -Wreturn-type" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `} /* { dg-bogus "control reaches end of non-void\[^\n\r\]*-Wreturn-type" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=c90 -pedantic-errors -Wreturn-type" }`.
- In-source diagnostic annotations: 7 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
