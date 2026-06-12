# Research: sources/gcc/gcc/testsuite/gcc.dg/Wpointer-to-int-cast-3.c

## Purpose
Test -Wno-pointer-to-int-cast. This GCC C testsuite file targets the `Wpointer-to-int-cast-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wno-pointer-to-int-cast" }`.

## Important APIs/Data Structures
- Functions: `char f (void)`; `void * g (void)`.
- Key globals or file-scope declarations: `void *p;`; `char c;`.

## Control Flow
Top-level control flow is carried by `f`, `g`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wno-pointer-to-int-cast" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wno-pointer-to-int-cast" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
