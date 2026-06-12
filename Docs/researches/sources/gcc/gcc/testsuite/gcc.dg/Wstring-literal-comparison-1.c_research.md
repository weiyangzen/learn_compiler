# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstring-literal-comparison-1.c

## Purpose
PR c/7776 This GCC C testsuite file targets the `Wstring-literal-comparison-1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Waddress" }`.

## Important APIs/Data Structures
- Functions: `int test1(char *ptr)`; `int test2()`; `int test3()`; `int test4()`; `int test5()`.

## Control Flow
Top-level control flow is carried by `test1`, `test2`, `test3`, `test4`, `test5`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Waddress" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Waddress" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
