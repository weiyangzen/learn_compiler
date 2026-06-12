# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-8.c

## Purpose
PR tree-optimization/84095 - false-positive -Wrestrict warnings for memcpy within array This GCC C testsuite file targets the `Wrestrict-8.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_1_dim_var (int i, int j)`; `void test_2_dim (int i, int j)`; `void test_single_2_dim_major (int i)`; `void test_single_2_dim_minor (int i)`; `void test_single_2_dim_major_minor (int i, int j)`.
- External declarations: `extern void* memcpy (void* restrict, const void* restrict, size_t);`; `void foo (void *);`.
- Data structures: `struct S1 { char c; }`; `struct S4 { char a4[4]; }`; `struct { int i; }`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.
- Key globals or file-scope declarations: `a8_1[8];`; `a2_4[2];`; `a2[2][8];`.
- Preprocessor surface: `#define T(d, s, n)   do { memcpy (d, s, n); foo (d); } while (0)`.

## Control Flow
Top-level control flow is carried by `test_1_dim_var`, `test_2_dim`, `test_single_2_dim_major`, `test_single_2_dim_minor`, `test_single_2_dim_major_minor`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include while/do-while loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `memcpy (&a2[i], &a2[0], sizeof *a2); /* { dg-bogus "\\\[-Wrestrict]" }`; `memcpy (&a2[i][0], &a2[0][0], sizeof a2[0][0]); /* { dg-bogus "\\\[-Wrestrict]" }`; `memcpy (&a2[i][j], &a2[0][0], sizeof a2[0][0]); /* { dg-bogus "\\\[-Wrestrict]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 28 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
