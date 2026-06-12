# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-10.c

## Purpose
PR tree-optimization/84526 - ICE in generic_overlap This GCC C testsuite file targets the `Wrestrict-10.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 16 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void __attribute__ ((noclone, noinline)) test_arr_memcpy_1 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_memcpy_2 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strcat_1 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strcat_2 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strncat_1 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strncat_2 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strcpy_1 (void)`; `void __attribute__ ((noclone, noinline)) test_arr_strcpy_2 (void)` ...
- External declarations: `extern void* memcpy (void* restrict, const void* restrict, size_t);`; `extern char* strcat (char* restrict, const char* restrict);`; `extern char* strcpy (char* restrict, const char* restrict);`; `extern char* strncat (char* restrict, const char* restrict, size_t);`; `extern char* strncpy (char* restrict, const char* restrict, size_t);`.
- Data structures: `struct { char a[1]; }`; `struct S { int a; char b[10]; }`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `b;`; `int i;`; `size_t n;`; `d;`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `test_arr_memcpy_1`, `test_arr_memcpy_2`, `test_arr_strcat_1`, `test_arr_strcat_2`, `test_arr_strncat_1`, `test_arr_strncat_2`, `test_arr_strcpy_1`, `test_arr_strcpy_2`, `test_obj_memcpy_1`, `test_obj_memcpy_2`, `test_obj_strcpy_1`, `test_obj_strcpy_2`, `test_obj_strncat_1`, `test_obj_strncat_2`, `test_obj_strncpy_1`, `test_obj_strncpy_2`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict" }`.
- In-source diagnostic annotations: 8 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
