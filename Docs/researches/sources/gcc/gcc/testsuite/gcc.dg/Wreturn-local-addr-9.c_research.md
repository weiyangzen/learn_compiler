# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-9.c

## Purpose
PR c/71924 - missing -Wreturn-local-addr returning alloca result Test derived from gcc.c-torture/execute/20071108-1.c.  It shows a false positive at -Os caused by the jump threading/vrp1 pass. This GCC C testsuite file targets the `Wreturn-local-addr-9.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Os -fdump-tree-optimized" }`.

## Important APIs/Data Structures
- Functions: `__attribute__ ((noinline)) struct S* g (int i)`.
- External declarations: `void* f (void);`.
- Data structures: `struct S { int i; };`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `g`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Os -fdump-tree-optimized" }`.
- Target or expectation gating: `return p; /* { dg-bogus "may return address of local variable" "" { xfail *-*-* } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `return p; /* { dg-bogus "may return address of local variable" "" { xfail *-*-* } }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Os -fdump-tree-optimized" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
