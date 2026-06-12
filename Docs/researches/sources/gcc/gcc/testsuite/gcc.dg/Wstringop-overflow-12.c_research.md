# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-12.c

## Purpose
PR tree-optimization/89350 - Wrong -Wstringop-overflow warning on a variable offset from the end of an array Test exercising -Wstringop-truncation alone, with -Warray-bounds explicitly disabled. This GCC C testsuite file targets the `Wstringop-overflow-12.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wno-array-bounds -Wstringop-overflow -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_memcpy_array_cst_range_off (const void *s)`; `void test_memcpy_array_range_range_off (const void *s)`; `void test_memset_array_unsigned_off (void)`; `void test_memset_memarray (void)`; `void test_memcpy_array_signed_off (const void *s)`.
- External declarations: `extern void* memcpy (void*, const void*, size_t);`; `extern void* memset (void*, int, size_t);`; `void sink (void*);`.
- Data structures: `struct MemArray { char a7[7], a3[3], c; };`.
- Key globals or file-scope declarations: `extern char ga7[7];`; `extern struct MemArray gma;`.
- Preprocessor surface: `#define T(d, n) (memcpy ((d), s, (n)), sink (d))`; `#undef T`; `#define T(d, n) (memset ((d), 0, (n)), sink (d))`; `#undef T`; `#define T(d, n) (memcpy ((d), s, (n)), sink (d))`.
- Includes: `#include "range.h"`.

## Control Flow
Top-level control flow is carried by `test_memcpy_array_cst_range_off`, `test_memcpy_array_range_range_off`, `test_memset_array_unsigned_off`, `test_memset_memarray`, `test_memcpy_array_signed_off`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wno-array-bounds -Wstringop-overflow -ftrack-macro-expansion=0" }`.
- Target or expectation gating: `T (d + SR (-2, -1), 2); /* { dg-warning "writing 2 bytes into a region of size 7 " "pr89428" { xfail *-*-* } }`; `T (d + SR (-2, -1), 2); /* { dg-warning "writing 2 bytes into a region of size 7 " "pr89428" { xfail *-*-* } }`; `T (d + UR (0, 1), 7); /* { dg-warning ".memset. writing 6 bytes into a region of size 5 overflows the destination" "pr89428" { xfail *-*-* } }`; `T (d + UR (1, 2), 6); /* { dg-warning ".memset. writing 6 bytes into a region of size 5 overflows the destination" "pr89350" { xfail *-*-* } }`; `T (d + UR (1, 2), 7); /* { dg-warning "writing 7 bytes into a region of size 5 " "pr85350" { xfail *-*-* } }`.
- Local includes named by the file: `sources/gcc/gcc/testsuite/gcc.dg/range.h`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wno-array-bounds -Wstringop-overflow -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 24 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
