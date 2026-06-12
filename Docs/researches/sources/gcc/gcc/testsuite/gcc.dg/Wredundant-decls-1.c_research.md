# Research: sources/gcc/gcc/testsuite/gcc.dg/Wredundant-decls-1.c

## Purpose
PR 16684: no redundant declaration warnings should issue the first time a built-in function is declared. This GCC C testsuite file targets the `Wredundant-decls-1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The file is primarily declarative and shapes analysis context for compile-time diagnostics. Its behavior is gated by `{ dg-options "-Wredundant-decls" }`.

## Important APIs/Data Structures
- External declarations: `void *malloc (__SIZE_TYPE__);`; `void *malloc (__SIZE_TYPE__);`.

## Control Flow
There is no runtime-oriented execution contract here; GCC's parser, folder, and warning passes are the real consumers of the file. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wredundant-decls" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `void *malloc (__SIZE_TYPE__); /* { dg-bogus "redundant" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The main maintenance risk is exact warning text or warning presence drift as GCC diagnostics evolve.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wredundant-decls" }`.
- In-source diagnostic annotations: 2 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
