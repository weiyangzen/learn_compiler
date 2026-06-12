# Research: sources/gcc/gcc/testsuite/gcc.dg/Wsign-conversion.c

## Purpose
Test for diagnostics for implicit conversions between signed and unsigned integer types. These tests come from gcc/testsuite/gcc.dg/overflow-warn-2.c This GCC C testsuite file targets the `Wsign-conversion.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=c99 -fsigned-char -Wsign-conversion" }`.

## Important APIs/Data Structures
- Functions: `void h (int x)`; `unsigned fui (unsigned a)`.
- External declarations: `void fsc (signed char sc);`; `void fuc (unsigned char uc);`; `unsigned fui (unsigned int ui);`; `void fsi (signed int ui);`; `void fsi32 (__INT32_TYPE__ ui);`.
- Includes: `#include <limits.h>`.

## Control Flow
Top-level control flow is carried by `h`, `fui`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=c99 -fsigned-char -Wsign-conversion" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=c99 -fsigned-char -Wsign-conversion" }`.
- In-source diagnostic annotations: 36 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
