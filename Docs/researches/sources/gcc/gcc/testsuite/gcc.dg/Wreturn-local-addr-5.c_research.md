# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-5.c

## Purpose
PR c/71924 - missing -Wreturn-local-addr returning alloca result This GCC C testsuite file targets the `Wreturn-local-addr-5.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `void* loop_idx (int x)`; `void* loop_ptr (int i, int x)`.
- External declarations: `void sink (void*);`.

## Control Flow
Top-level control flow is carried by `loop_idx`, `loop_ptr`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, for-loops, conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- Target or expectation gating: `return p; /* { dg-warning "(returns|may return) address of local variable" "missing location" { xfail *-*-* } }`; `{ dg-warning "(returns|may return) address of local variable" "pr90735" { target *-*-* } 0 }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `char a[32]; /* { dg-message "declared here" }`; `char a[32]; /* { dg-message "declared here" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 5 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
