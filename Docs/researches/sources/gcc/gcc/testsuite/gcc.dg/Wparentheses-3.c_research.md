# Research: sources/gcc/gcc/testsuite/gcc.dg/Wparentheses-3.c

## Purpose
Test operation of -Wparentheses.  Warnings for assignments used as truth-values. This GCC C testsuite file targets the `Wparentheses-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Wparentheses -std=gnu99" }`.

## Important APIs/Data Structures
- Functions: `int bar (void)`.
- External declarations: `int foo (int);`.
- Key globals or file-scope declarations: `int a, b, c;`; `_Bool d;`.

## Control Flow
Top-level control flow is carried by `bar`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, for-loops, while/do-while loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wparentheses -std=gnu99" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wparentheses -std=gnu99" }`.
- In-source diagnostic annotations: 12 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
