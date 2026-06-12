# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-15.c

## Purpose
PR 85365 - -Wrestrict false positives with -fsanitize=undefined This GCC C testsuite file targets the `Wrestrict-15.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -fsanitize=undefined" }`.

## Important APIs/Data Structures
- Functions: `size_t t1 (char *g, int i)`; `void t2 (char *g, int i)`; `void t3 (char *g, int i)`; `void t4 (char *p, char *q)`.
- External declarations: `char *strcpy (char *, const char *);`; `char *strcat (char *, const char *);`; `size_t strlen (char *);`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `extern char a[], b[], d[];`.

## Control Flow
Top-level control flow is carried by `t1`, `t2`, `t3`, `t4`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -fsanitize=undefined" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `strcpy (g + 4, i ? b : a); /* { dg-bogus "\\\[-Wrestrict]" }`; `strcpy (g + 4, i ? b : a); /* { dg-bogus "\\\[-Wrestrict]" }`; `strcat (g + 4, i ? b : a); /* { dg-bogus "\\\[-Wrestrict]" }`; `strcpy (p, q); /* { dg-bogus "\\\[-Wrestrict]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -fsanitize=undefined" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
