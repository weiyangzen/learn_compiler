# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-nested-3.c

## Purpose
This GCC C testsuite file targets the `Wreturn-nested-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "" }`.

## Important APIs/Data Structures
- Functions: `void *a0()`; `void *a1()`; `void *a2()`; `void *a3()`; `void *a4()`.

## Control Flow
Top-level control flow is carried by `a0`, `a1`, `a2`, `a3`, `a4`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "" }`.
- Target or expectation gating: `{ dg-require-effective-target trampolines }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "" }`.
- Effective-target guards: `{ dg-require-effective-target trampolines }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
