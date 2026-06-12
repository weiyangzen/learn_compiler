# Research: sources/gcc/gcc/testsuite/gcc.dg/Wsequence-point-pr18050.c

## Purpose
PR 18050 : bogus warning with -Wsequence-point This GCC C testsuite file targets the `Wsequence-point-pr18050.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wsequence-point" }`.

## Important APIs/Data Structures
- Functions: `void foo(struct x *y)`; `void zz(int a, int *b)`; `void baz(void)`.
- External declarations: `void bar(struct x*, int *);`.
- Data structures: `struct x { int i; };`.

## Control Flow
Top-level control flow is carried by `foo`, `zz`, `baz`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wsequence-point" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `zz(++a, &a); /* { dg-bogus "operation on 'a' may be undefined" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wsequence-point" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
