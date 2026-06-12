# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-11.c

## Purpose
PR tree-optimization/89350 - Wrong -Wstringop-overflow warning on a variable offset from the end of an array Test exercising -Wstringop-truncation with -Wall. -Wstringop-truncation is disabled to avoid warnings for strncpy This GCC C testsuite file targets the `Wstringop-overflow-11.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 11 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `while (0) void test_memset_array_cst_range_off (void)`; `void test_memset_array_range_cst_off (void)`; `void test_memset_array_range_range_off (void)`; `while (0) void test_memcpy_array_cst_range_off (const void *s)`; `void test_memcpy_array_range_cst_off (const void *s)`; `void test_memcpy_array_range_range_off (const void *s)`; `while (0) void test_strcpy_array_cst_range_off (void)`; `void test_strcpy_array_range_cst_off (const char *s)` ...
- External declarations: `extern void* memcpy (void*, const void*, size_t);`; `extern void* memset (void*, int, size_t);`; `extern char* strcpy (char*, const char*);`; `extern char* strncpy (char*, const char*, size_t);`; `void sink (void*);`.
- Preprocessor surface: `#define CAT(pfx, line) pfx ## line`; `#define CONCAT(pfx, line) CAT (pfx, line)`; `#define UNIQ_NAME(pfx) CONCAT (pfx, __LINE__)`; `#define T(off1, off2, n)			\`; `#undef T`; `#define T(off1, off2, n)			\`; `#undef T`; `#define T(off1, off2, n)			\` ...
- Includes: `#include "range.h"`.

## Control Flow
Top-level control flow is carried by `test_memset_array_cst_range_off`, `test_memset_array_range_cst_off`, `test_memset_array_range_range_off`, `test_memcpy_array_cst_range_off`, `test_memcpy_array_range_cst_off`, `test_memcpy_array_range_range_off`, `test_strcpy_array_cst_range_off`, `test_strcpy_array_range_cst_off`, `test_strncpy_array_cst_range_off`, `test_strncpy_array_range_cst_off`, `test_strncpy_array_range_range_off`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include while/do-while loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.
- Local includes named by the file: `sources/gcc/gcc/testsuite/gcc.dg/range.h`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wno-stringop-truncation -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 70 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
