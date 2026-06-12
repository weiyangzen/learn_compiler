# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-2.c

## Purpose
Bogus warning for a double declaration of the same extern variable, first at file scope, then at block scope.  PR 13129. This GCC C testsuite file targets the `Wshadow-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wshadow" }`.

## Important APIs/Data Structures
- Functions: `void dummy()`.
- Key globals or file-scope declarations: `extern struct foo bar;`.

## Control Flow
Top-level control flow is carried by `dummy`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Compiler mode: `{ dg-options "-Wshadow" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `extern struct foo bar; /* { dg-bogus "shadows" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Build flags: `{ dg-options "-Wshadow" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
