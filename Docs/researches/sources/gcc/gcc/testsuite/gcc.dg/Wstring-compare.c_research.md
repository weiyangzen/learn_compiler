# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstring-compare.c

## Purpose
PR tree-optimization/90879 - fold zero-equality of strcmp between a longer string and a smaller array This GCC C testsuite file targets the `Wstring-compare.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, `dg-bogus`, not with runtime checks. The translation unit exposes 7 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wextra -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void strcmp_array_lit (void)`; `void strcmp_array_pstr (void)`; `void strcmp_array_cond_pstr (int i)`; `void strcmp_array_copy (void)`; `void strcmp_member_array_lit (const struct S *p)`; `void strncmp_array_lit (void)`; `void strncmp_strarray_copy (void)`.
- External declarations: `void sink (int, ...);`.
- Data structures: `struct S { char a4[4], c; };`.
- Key globals or file-scope declarations: `extern char a4[4];`; `extern char a5[5];`; `extern char b4[4];`.
- Preprocessor surface: `#define T(a, b) sink (0 == strcmp (a, b), a, b)`; `#undef T`; `#define T(a, b, n) sink (0 == strncmp (a, b, n), a, b)`.
- Includes: `#include "strlenopt.h"`.

## Control Flow
Top-level control flow is carried by `strcmp_array_lit`, `strcmp_array_pstr`, `strcmp_array_cond_pstr`, `strcmp_array_copy`, `strcmp_member_array_lit`, `strncmp_array_lit`, `strncmp_strarray_copy`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wextra -ftrack-macro-expansion=0" }`.
- Target or expectation gating: `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }`; `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }`; `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }`; `T (p->a4, "1234"); // { dg-warning "length 4 and an array of size 4 " "pr92765" { xfail *-*-* } }`; `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }` ...
- Local includes named by the file: `sources/gcc/gcc/testsuite/gcc.dg/strlenopt.h`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }`; `if (cmp) // { dg-message "in this expression" }`; `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }`; `if (c) // { dg-message "in this expression" }`; `{ dg-bogus "in this expression" "unwanted note" { target *-*-* } .-1 }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wextra -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 45 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
