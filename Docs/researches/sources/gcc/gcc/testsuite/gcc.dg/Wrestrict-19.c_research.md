# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-19.c

## Purpose
PR middle-end/89934 - ICE on a call with fewer arguments to strncpy declared without prototype This GCC C testsuite file targets the `Wrestrict-19.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-prune-output`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu17 -O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `char* f0 (char *s)`; `char* f1 (char *s)`; `char* f2 (char *s)`; `void f3 (char *s, size_t n, const char *t)`.
- External declarations: `char *strncpy ();`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.

## Control Flow
Top-level control flow is carried by `f0`, `f1`, `f2`, `f3`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu17 -O2 -Wall" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-prune-output "\\\[-Wbuiltin-declaration-mismatch]" }`; `{ dg-prune-output "\\\[-Wint-conversion]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu17 -O2 -Wall" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
