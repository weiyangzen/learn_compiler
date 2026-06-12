# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-7.c

## Purpose
PR tree-optimization/83698 - bogus offset in -Wrestrict messages for strcat of unknown strings This GCC C testsuite file targets the `Wrestrict-7.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_strcat_array_cst_offset (void)`; `void test_strcat_ptr_cst_offset (char *d)`; `void test_strcat_array_var_offset (int i, int j)`; `void test_strcat_ptr_var_offset (char *d, int i, int j)`.
- External declarations: `extern char* strcat (char*, const char*);`; `void sink (char*);`.
- Key globals or file-scope declarations: `extern char arr[];`.
- Preprocessor surface: `#define T(d, s) sink (strcat (d, s))`.

## Control Flow
Top-level control flow is carried by `test_strcat_array_cst_offset`, `test_strcat_ptr_cst_offset`, `test_strcat_array_var_offset`, `test_strcat_ptr_var_offset`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 19 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
