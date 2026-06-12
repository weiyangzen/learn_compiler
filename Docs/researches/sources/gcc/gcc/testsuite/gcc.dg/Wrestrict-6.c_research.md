# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-6.c

## Purpose
PR tree-optimization/83640 - ice in generic_overlap, at gimple-ssa-warn-restrict.c:814 Test to verify that a pointer offset range whose upper bound is less than its lower bound (when interpreted as a signed integer) is handled This GCC C testsuite file targets the `Wrestrict-6.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void warn_2_smax_p2 (void)`; `void nowarn_3_smax_p2 (void)`; `void warn_2u_smax_p2 (void)`; `void nowarn_3u_smax_p2 (void)`.
- External declarations: `extern char* strcpy (char*, const char*);`; `extern char* stpcpy (char*, const char*);`; `void sink (void*);`.
- Includes: `#include "range.h"`.

## Control Flow
Top-level control flow is carried by `warn_2_smax_p2`, `nowarn_3_smax_p2`, `warn_2u_smax_p2`, `nowarn_3u_smax_p2`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict" }`.
- Local includes named by the file: `sources/gcc/gcc/testsuite/gcc.dg/range.h`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Include-based cases are brittle with respect to line mapping and note emission because they assert include-stack or wrapper context.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
