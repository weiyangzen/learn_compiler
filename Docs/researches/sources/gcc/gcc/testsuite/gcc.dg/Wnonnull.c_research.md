# Research: sources/gcc/gcc/testsuite/gcc.dg/Wnonnull.c

## Purpose
PR tree-optimization/83369 - Missing diagnostics during inlining This GCC C testsuite file targets the `Wnonnull.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `__attribute ((nonnull (1, 2))) inline char* my_strcpy (char *restrict dst, const char *restrict src, __SIZE_TYPE__ size)`; `void test (struct Test* test)`.
- External declarations: `extern __SIZE_TYPE__ strlen (const char *__s) __attribute ((pure)) __attribute ((nonnull (1)));`; `extern void *memcpy (void *__restrict __dest, const void *__restrict __src, __SIZE_TYPE__ __n) __attribute ((nonnull (1, 2)));`.
- Data structures: `struct Test { const char* s1; const char* s2; };`.
- Key globals or file-scope declarations: `char buf[100];`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `my_strcpy`, `test`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- Target or expectation gating: `{ dg-message "function .my_strcpy..*inlined from .test." "" { target *-*-* } 0 }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-message "function .my_strcpy..*inlined from .test." "" { target *-*-* } 0 }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
