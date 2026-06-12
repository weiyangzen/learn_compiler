# Research: sources/gcc/gcc/testsuite/gcc.dg/Wold-style-definition-1.c

## Purpose
Test for warning about old-style function definition. This GCC C testsuite file targets the `Wold-style-definition-1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wold-style-definition -std=gnu89" }`.

## Important APIs/Data Structures
- Functions: `void bar1 ()`; `void bar2 ()`; `void bar3 (a)`; `void bar4 (a)`; `void bar5 (int a)`; `void bar6 (void)`.
- External declarations: `void bar (a) int a;`; `extern void bar2 (void);`; `extern void bar3 (int);`.

## Control Flow
Top-level control flow is carried by `bar1`, `bar2`, `bar3`, `bar4`, `bar5`, `bar6`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wold-style-definition -std=gnu89" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wold-style-definition -std=gnu89" }`.
- In-source diagnostic annotations: 5 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
