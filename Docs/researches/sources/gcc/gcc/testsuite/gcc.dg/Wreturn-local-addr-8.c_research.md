# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-8.c

## Purpose
Test to verify that a MAX_EXPR and MIN_EXPR in a return statement is handled correctly and that all local variables whose address is or may be returned are identified. This GCC C testsuite file targets the `Wreturn-local-addr-8.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `void* test_max_2 (void)`; `void* test_max_3 (void)`; `void* test_min_2 (void)`; `void* test_min_3 (void)`; `void* test_min_2_phi (int i)`; `void* test_min_3_phi (int i)`.
- External declarations: `char* sink (char*, ...);`.

## Control Flow
Top-level control flow is carried by `test_max_2`, `test_max_3`, `test_min_2`, `test_min_3`, `test_min_2_phi`, `test_min_3_phi`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- Target or expectation gating: `{ dg-warning "may return address of local variable" "missing location" { xfail *-*-* } }`; `{ dg-warning "may return address of local variable" "missing location" { xfail *-*-* } }`; `{ dg-warning "may return address of local variable" "missing location" { xfail *-*-* } }`; `{ dg-warning "may return address of local variable" "pr90735" { target *-*-* } 0 }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `char c; /* { dg-message "declared here" }`; `char c; /* { dg-message "declared here" }`; `char d; /* { dg-message "declared here" }`; `char c; /* { dg-message "declared here" }`; `char c; /* { dg-message "declared here" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 17 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
