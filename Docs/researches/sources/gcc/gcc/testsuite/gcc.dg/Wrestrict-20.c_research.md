# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-20.c

## Purpose
PR c/84919 - bogus -Wrestrict on sprintf %p with destination as argument -O2 isn't strictly necessary but setting also verifies that the sprintf/ strlen pass doesn't warn with non-constant arguments. This GCC C testsuite file targets the `Wrestrict-20.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `void test_warn (char *p)`; `void test_nowarn_front_end (char *d)`; `void test_nowarn_sprintf_pass (char *d)`.
- External declarations: `extern int sprintf (char* restrict, const char* restrict, ...);`; `extern int snprintf (char* restrict, __SIZE_TYPE__, const char* restrict, ...);`.
- Key globals or file-scope declarations: `char a[32];`.

## Control Flow
Top-level control flow is carried by `test_warn`, `test_nowarn_front_end`, `test_nowarn_sprintf_pass`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
