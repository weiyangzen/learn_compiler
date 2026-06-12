# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-14.c

## Purpose
Test to verify that past-the-end multibyte writes via lvalues of wider types than char are diagnosed. } } This GCC C testsuite file targets the `Wstringop-overflow-14.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wno-array-bounds" }`, `{ dg-additional-options "-mtune=generic" { target { i?86-*-* x86_64-*-* } } }`.

## Important APIs/Data Structures
- Functions: `void test_memcpy_cond (int i)`; `void test_int16 (void)`; `void test_int32 (void)`; `void test_int64 (void)`.
- External declarations: `void* memcpy (void*, const void*, size_t);`; `char* strcpy (char*, const char*);`.
- Typedefs: `typedef __INT16_TYPE__ int16_t;`; `typedef __INT32_TYPE__ int32_t;`; `typedef __INT64_TYPE__ int64_t;`; `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `char a4[4], a8[8], a16[16];`; `const char s4[] = "1234";`; `const char t4[] = "4321";`.

## Control Flow
Top-level control flow is carried by `test_memcpy_cond`, `test_int16`, `test_int32`, `test_int64`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wno-array-bounds" }`; `{ dg-additional-options "-mtune=generic" { target { i?86-*-* x86_64-*-* } } }`.
- Target or expectation gating: `{ dg-require-effective-target int32plus }`; `{ dg-additional-options "-mtune=generic" { target { i?86-*-* x86_64-*-* } } }`; `(int16_t*)p = 0; // { dg-warning "writing 4 bytes into a region of size 3" "pr102706" { target { vect_slp_v2hi_store_unalign } } }`; `(int16_t*)(p + 2) = 0; // { dg-warning "writing 2 bytes into a region of size 1" "pr102706" { xfail { vect_slp_v2hi_store_unalign } } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wno-array-bounds" }`; `{ dg-additional-options "-mtune=generic" { target { i?86-*-* x86_64-*-* } } }`.
- Effective-target guards: `{ dg-require-effective-target int32plus }`.
- In-source diagnostic annotations: 5 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
