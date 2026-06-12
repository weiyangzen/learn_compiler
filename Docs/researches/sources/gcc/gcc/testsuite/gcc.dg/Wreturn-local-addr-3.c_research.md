# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-3.c

## Purpose
PR c/71924 - missing -Wreturn-local-addr returning alloca result This GCC C testsuite file targets the `Wreturn-local-addr-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 21 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `ATTR (noipa) void* return_local_diff_cst (void)`; `ATTR (noipa) void* return_local_diff_var (int i, int j)`; `ATTR (noipa) void* return_2_locals (int i)`; `ATTR (noipa) intptr_t return_int_2_locals (int i)`; `ATTR (noipa) void* return_2_locals_ptrcond (void *q)`; `ATTR (noipa) void* return_2_locals_ptrinc (void *q)`; `ATTR (noipa) void* return_3_locals (int i)`; `ATTR (noipa) void* return_3_locals_ptrcond (void *p, void *q)` ...
- External declarations: `void sink (void*, ...);`.
- Data structures: `struct A { int a, b, c; };`; `struct B { int a, b, c[]; };`.
- Typedefs: `typedef __INTPTR_TYPE__ intptr_t;`.
- Key globals or file-scope declarations: `extern int g1[5], g2[5], g3[5], g4[5], g5[5];`.
- Preprocessor surface: `#define ATTR(...) __attribute__ ((__VA_ARGS__))`.
- Compiler builtins under test: `__builtin_alloca`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `return_local_diff_cst`, `return_local_diff_var`, `return_2_locals`, `return_int_2_locals`, `return_2_locals_ptrcond`, `return_2_locals_ptrinc`, `return_3_locals`, `return_3_locals_ptrcond`, `return_5_locals`, `return_1_global_4_locals`, `return_2_globals_3_locals`, `return_3_globals_2_locals`, `return_4_globals_1_local`, `return_all_globals`, `return_2_alloca_local_cstoff`, `return_alloca_local_cstoff`, `return_local_alloca_cstoff`, `return_2_locals_cstoff`, `return_2_globals_3_locals_cstoff`, `return_3_globals_alloca_local_varoff`, `return_3_globals_2_locals_varoff`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `int a[1]; /* { dg-message "declared here" }`; `int b[2]; /* { dg-message "declared here" }`; `int a[1]; /* { dg-message "declared here" }`; `int b[2]; /* { dg-message "declared here" }`; `int a[1]; /* { dg-message "declared here" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 59 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
