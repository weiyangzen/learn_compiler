# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-14.c

## Purpose
PR tree-optimization/83456 - -Wrestrict false positive on a non-overlapping memcpy in an inline function Verify that calls to built-in functions are diagnosed when the pointer arguments to their restrict-qualified parameters are the same (the absence This GCC C testsuite file targets the `Wrestrict-14.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 8 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wrestrict -Wno-stringop-truncation" }`.

## Important APIs/Data Structures
- Functions: `void test_memcpy (char *p, struct S *q, size_t n)`; `void test_mempcpy (char *p, struct S *q, size_t n)`; `void test_strncat (char *p, struct S *q, size_t n)`; `void test_strcat (char *p, struct S *q, size_t n)`; `void test_stpncpy (char *p, struct S *q, size_t n)`; `void test_stpcpy (char *p, struct S *q, size_t n)`; `void test_strncpy (char *p, struct S *q, size_t n)`; `void test_strcpy (char *p, struct S *q, size_t n)`.
- External declarations: `extern void* memcpy (void* restrict, const void* restrict, size_t);`; `extern void* mempcpy (void* restrict, const void* restrict, size_t);`; `extern char* stpncpy (char* restrict, const char* restrict, size_t);`; `extern char* stpcpy (char* restrict, const char* restrict);`; `extern char* strncat (char* restrict, const char* restrict, size_t);`; `extern char* strcat (char* restrict, const char* restrict);`; `extern char* strncpy (char* restrict, const char* restrict, size_t);`; `extern char* strcpy (char* restrict, const char* restrict);` ...
- Data structures: `struct S { char a[4]; char *p; }`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `s;`.

## Control Flow
Top-level control flow is carried by `test_memcpy`, `test_mempcpy`, `test_strncat`, `test_strcat`, `test_stpncpy`, `test_stpcpy`, `test_strncpy`, `test_strcpy`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wrestrict -Wno-stringop-truncation" }`.
- Target or expectation gating: `memcpy (&q->a[0], q->a, n); /* { dg-warning "\\\[-Wrestrict]" "bug ????" { xfail *-*-* } }`; `memcpy (q, q->a, n); /* { dg-warning "\\\[-Wrestrict]" "bug ????" { xfail *-*-* } }`; `mempcpy (&q->a[0], q->a, n); /* { dg-warning "\\\[-Wrestrict]" "bug ????" { xfail *-*-* } }`; `mempcpy (q, q->a, n); /* { dg-warning "\\\[-Wrestrict]" "bug ????" { xfail *-*-* } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wrestrict -Wno-stringop-truncation" }`.
- In-source diagnostic annotations: 50 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
