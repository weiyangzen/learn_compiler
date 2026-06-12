# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-5.c

## Purpose
PR tree-optimization/83655 - ICE on an invalid call to memcpy declared with no prototype Test to verify that valid calls to common restrict-qualified built-in functions declared with no prototype are checked for overlap, and that This GCC C testsuite file targets the `Wrestrict-5.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-prune-output`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu17 -O2 -fpermissive -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void test_memcpy_warn (char *d)`; `void test_memcpy_nowarn (char *d)`; `void test_strncpy_warn (char *d)`; `void test_strncpy_nowarn (char *d)`.
- External declarations: `void* memcpy ();`; `char* strncpy ();`.

## Control Flow
Top-level control flow is carried by `test_memcpy_warn`, `test_memcpy_nowarn`, `test_strncpy_warn`, `test_strncpy_nowarn`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu17 -O2 -fpermissive -Wrestrict" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-prune-output "\\\[-Wbuiltin-declaration-mismatch]" }`; `{ dg-prune-output "\\\[-Wint-conversion]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu17 -O2 -fpermissive -Wrestrict" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
