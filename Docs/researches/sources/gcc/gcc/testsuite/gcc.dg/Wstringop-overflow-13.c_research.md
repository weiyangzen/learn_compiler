# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-13.c

## Purpose
PR middle-end/89957 - ICE calling strnlen with an int128_t bound in a known range PR middle-end/89911 - ICE on a call with no arguments to strnlen declared with no prototype This GCC C testsuite file targets the `Wstringop-overflow-13.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-prune-output`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu17 -O2 -fpermissive -Wall" }`.

## Important APIs/Data Structures
- Functions: `size_t f0 (void)`; `size_t f1 (const char *s)`; `size_t f2 (const char *s)`; `size_t fi128 (const char *s, __int128_t n)`.
- External declarations: `extern size_t strnlen ();`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`.

## Control Flow
Top-level control flow is carried by `f0`, `f1`, `f2`, `fi128`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu17 -O2 -fpermissive -Wall" }`.
- Target or expectation gating: `return strnlen (s, n); /* { dg-warning "\\\[-Wbuiltin-declaration-mismatch]" "int128" { target int128 } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-prune-output "\\\[-Wint-conversion]" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu17 -O2 -fpermissive -Wall" }`.
- In-source diagnostic annotations: 5 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
