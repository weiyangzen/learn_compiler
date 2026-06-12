# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-4.c

## Purpose
This GCC C testsuite file targets the `Wshadow-4.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 5 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wshadow -Wsystem-headers" }`.

## Important APIs/Data Structures
- Functions: `void foo (double index1, double index2)`; `void foo1 (void)`; `void foo2 (void)`; `void foo3 (void)`; `void foo4 (void)`.
- External declarations: `extern void index2 (void);`.
- Includes: `#include "Wshadow-4.h"`.

## Control Flow
Top-level control flow is carried by `foo`, `foo1`, `foo2`, `foo3`, `foo4`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include nested functions.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wshadow -Wsystem-headers" }`.
- Target or expectation gating: `{ dg-message "declaration is here" "" { target *-*-* } 0 }`.
- Local includes named by the file: `sources/gcc/gcc/testsuite/gcc.dg/Wshadow-4.h`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `extern void index2 (void); /* { dg-message "declaration is here" }`; `{ dg-message "declaration is here" "" { target *-*-* } 0 }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wshadow -Wsystem-headers" }`.
- In-source diagnostic annotations: 6 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
