# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-26.c

## Purpose
Verify that sprintf calls with arrays or struct of arrays don't cause -Wrestrict false positives. This GCC C testsuite file targets the `Wrestrict-26.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wrestrict -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_array_of_arrays (void)`; `void test_array_of_structs (void)`.
- External declarations: `extern void sink (void*, ...);`; `extern int (sprintf) (char*, const char*, ...);`.
- Data structures: `struct A { char a[2][2][8]; char b[2][2][8]; char c[2][2][8]; };`.
- Key globals or file-scope declarations: `extern char ca[][2][8];`; `extern struct A aa[][2];`.
- Preprocessor surface: `#define sprintf(d, f, ...) (sprintf (d, f, __VA_ARGS__), sink (d))`; `#define NOWARN()`; `#undef NOWARN`; `#define NOWARN(D, S)				\`; `#define NOWARN_MEM(M1, M2)			\`.

## Control Flow
Top-level control flow is carried by `test_array_of_arrays`, `test_array_of_structs`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wrestrict -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wrestrict -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 20 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
