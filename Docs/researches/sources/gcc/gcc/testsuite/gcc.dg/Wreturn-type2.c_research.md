# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-type2.c

## Purpose
Test for cases that should not get the unconditional warning about missing return. This GCC C testsuite file targets the `Wreturn-type2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. It relies on the default testsuite invocation unless another translation unit includes it.

## Important APIs/Data Structures
- Functions: `f()`; `int g()`; `int main()`.
- External declarations: `extern void abort (void);`.

## Control Flow
Top-level control flow is carried by `f`, `g`, `main`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `f() {} /* { dg-bogus "" "no return warning" }`; `int g() { abort (); } /* { dg-bogus "" "no return warning" }`; `int main() {} /* { dg-bogus "" "no return warning" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- In-source diagnostic annotations: 3 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
