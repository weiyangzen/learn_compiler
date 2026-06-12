# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-11.c

## Purpose
PR tree-optimization/84526 - ICE in generic_overlap Unrelated to the ICE but rather to PR 84095 that introduced it, verify that calls to strncpy involving multidimensional arrays of structs don't trigger false positive -Wrestrict warnings. This GCC C testsuite file targets the `Wrestrict-11.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 8 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `while (0) void test_ma1_cst (const char *s)`; `void test_ma1_var_cst (const char *s, int i)`; `void test_ma1_var_var (const char *s, int i, int j)`; `void test_ma2_cst (const char *s)`; `void test_ma2_var (int i0, int j0, int i1, int j1)`; `void test_p2_var (struct MemArrays **p2, int i0, int j0, int i1, int j1)`; `void test_ma3_cst (const char *s)`; `void test_ma3_var (const char *s, int i0, int j0, int k0, int i1, int j1, int k1)`.
- External declarations: `extern char* strcpy (char*, const char*);`; `strcpy (src, "123");`; `\ strcpy (dst, src);`.
- Data structures: `struct MemArrays { char a1[4]; char a2[4][4]; char a3[4][4][4]; }`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `ma1[4], ma2[4][4], ma3[4][4][4];`.
- Preprocessor surface: `#define T(dst, src) do {				\`.

## Control Flow
Top-level control flow is carried by `test_ma1_cst`, `test_ma1_var_cst`, `test_ma1_var_var`, `test_ma2_cst`, `test_ma2_var`, `test_p2_var`, `test_ma3_cst`, `test_ma3_var`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include while/do-while loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `T (ma2[i0][j0].a1, ma2[i0][j1].a1); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (ma2[i0][j0].a1, ma2[i1][j1].a1); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (ma2[0][0].a2[i0], ma2[0][0].a2[j0]); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (ma2[0][i0].a2[0], ma2[0][i1].a2[0]); /* { dg-bogus "\\\[-Wrestrict]" }`; `T (ma2[i0][0].a2[0], ma2[i1][0].a2[0]); /* { dg-bogus "\\\[-Wrestrict]" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 19 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
