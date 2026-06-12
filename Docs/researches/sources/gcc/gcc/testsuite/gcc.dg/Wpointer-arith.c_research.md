# Research: sources/gcc/gcc/testsuite/gcc.dg/Wpointer-arith.c

## Purpose
PR 35058: -Werror= works only with some warnings. This GCC C testsuite file targets the `Wpointer-arith.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-error`, `dg-message`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-Werror=pointer-arith" }`.

## Important APIs/Data Structures
- Functions: `void *test()`.
- Key globals or file-scope declarations: `void *a;`.

## Control Flow
Top-level control flow is carried by `test`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Werror=pointer-arith" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `{ dg-message "some warnings being treated as errors" "" {target "*-*-*"} 0 }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Werror=pointer-arith" }`.
- In-source diagnostic annotations: 3 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
