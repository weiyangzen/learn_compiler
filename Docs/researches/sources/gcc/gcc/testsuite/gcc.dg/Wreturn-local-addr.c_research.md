# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr.c

## Purpose
This GCC C testsuite file targets the `Wreturn-local-addr.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-error`, `dg-message`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Werror=return-local-addr" }`.

## Important APIs/Data Structures
- Functions: `int* bad()`.

## Control Flow
Top-level control flow is carried by `bad`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do assemble }`.
- Compiler mode: `{ dg-options "-Werror=return-local-addr" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-message "some warnings being treated as errors" "" {target "*-*-*"} 0 }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do assemble }`.
- Build flags: `{ dg-options "-Werror=return-local-addr" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
