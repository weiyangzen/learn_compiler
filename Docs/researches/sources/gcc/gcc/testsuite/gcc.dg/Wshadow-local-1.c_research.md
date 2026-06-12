# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-local-1.c

## Purpose
This GCC C testsuite file targets the `Wshadow-local-1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wshadow=local" }`.

## Important APIs/Data Structures
- Functions: `void foo (double decl1)`; `void foo2 (int d)`; `void foo3 ()`.
- Key globals or file-scope declarations: `int decl1;`.

## Control Flow
Top-level control flow is carried by `foo`, `foo2`, `foo3`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wshadow=local" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `void foo2 (int d) /* { dg-message "shadowed declaration" }`; `int local; /* { dg-message "shadowed declaration" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wshadow=local" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
