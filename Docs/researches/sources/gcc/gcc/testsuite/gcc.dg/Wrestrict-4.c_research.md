# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-4.c

## Purpose
PR tree-optimization/83603 - ICE in builtin_memref at gcc/gimple-ssa-warn-restrict.c:238 Test to verify that invalid calls to built-in functions declared without a prototype don't cause an ICE. This GCC C testsuite file targets the `Wrestrict-4.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-prune-output`, not with runtime checks. The translation unit exposes 18 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu17 -O2 -Warray-bounds -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void* test_memcpy_0 ()`; `void* test_memcpy_1 (void *d)`; `void* test_memcpy_2 (void *d, const void *s)`; `void* test_memmove_0 ()`; `void* test_memmove_1 (void *d)`; `void* test_memmove_2 (void *d, const void *s)`; `void* test_stpcpy_0 ()`; `void* test_stpcpy_1 (char *d)` ...
- External declarations: `void* memcpy ();`; `void* memmove ();`; `char* stpcpy ();`; `char* strcat ();`; `char* strcpy ();`; `char* strncat ();`; `char* strncpy ();`.

## Control Flow
Top-level control flow is carried by `test_memcpy_0`, `test_memcpy_1`, `test_memcpy_2`, `test_memmove_0`, `test_memmove_1`, `test_memmove_2`, `test_stpcpy_0`, `test_stpcpy_1`, `test_strcat_0`, `test_strcat_1`, `test_strcpy_0`, `test_strcpy_1`, `test_strncat_0`, `test_strncat_1`, `test_strncat_2`, `test_strncpy_0`, `test_strncpy_1`, `test_strncpy_2`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu17 -O2 -Warray-bounds -Wrestrict" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-prune-output "conflicting types for built-in" }`; `{ dg-prune-output "\\\[-Wbuiltin-declaration-mismatch]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu17 -O2 -Warray-bounds -Wrestrict" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
