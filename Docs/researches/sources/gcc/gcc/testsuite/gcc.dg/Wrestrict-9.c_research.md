# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-9.c

## Purpose
PR tree-optimization/84095 - false-positive -Wrestrict warnings for strcpy within array This GCC C testsuite file targets the `Wrestrict-9.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 8 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -Wno-stringop-overflow -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_obj_2_dim_const (void)`; `void test_obj_nested_2_dim_const (void)`; `void test_obj_2_dim_var (int i, int j)`; `void test_obj_nested_2_dim_var (int i, int j)`; `void test_ref_2_dim_const (struct MemArrays *p)`; `void test_ref_2_dim_var (struct MemArrays *p, int i, int j)`; `void test_obj_3_dim_var (int i, int j)`; `void test_obj_3_dim_const (struct MemArrays *p)`.
- External declarations: `extern void* memcpy (void* restrict, const void* restrict, size_t);`; `extern char* strcpy (char* restrict, const char* restrict);`.
- Data structures: `struct MemArrays { char pad[8]; char a2[3][9]; char a3[3][4][9]; }`; `struct NestedMemArrays { struct MemArrays ma; struct MemArrays ma1[2]; }`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `a[2];`; `nma[2];`; `const char *str = "1234567";`.
- Preprocessor surface: `#define T(d, s)   strcpy (d, s)`.

## Control Flow
Top-level control flow is carried by `test_obj_2_dim_const`, `test_obj_nested_2_dim_const`, `test_obj_2_dim_var`, `test_obj_nested_2_dim_var`, `test_ref_2_dim_const`, `test_ref_2_dim_var`, `test_obj_3_dim_var`, `test_obj_3_dim_const`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -Wno-stringop-overflow -ftrack-macro-expansion=0" }`.
- Target or expectation gating: `T (nma[0].ma.a2[0] + 1, s); /* { dg-warning "accessing 8 bytes at offsets 1 and 0 overlaps 7 bytes at offset 1" "bug " { xfail *-*-* } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `T (a[i].a2[0], s); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (a[0].a2[i], s); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (nma[i].ma.a2[0], s); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (nma[0].ma.a2[i], s); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (p[i].a2[0], s); /* { dg-bogus "\\\[-Wrestrict]" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -Wno-stringop-overflow -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 9 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
