# Research: sources/gcc/gcc/testsuite/gcc.dg/Wredundant-decls-2.c

## Purpose
Test for -Wredundant-decls warnings This GCC C testsuite file targets the `Wredundant-decls-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The file is primarily declarative and shapes analysis context for compile-time diagnostics. Its behavior is gated by `{ dg-options "-Wredundant-decls" }`.

## Important APIs/Data Structures
- Key globals or file-scope declarations: `int j = 5;`; `int j;`; `static int k;`; `static int k = 5;`; `static int k;`; `static int l = 5;`; `static int l;`; `static int m;` ...

## Control Flow
There is no runtime-oriented execution contract here; GCC's parser, folder, and warning passes are the real consumers of the file. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wredundant-decls" }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `int j = 5; /* { dg-message "5:note: previous" }`; `static int k = 5; /* { dg-message "12:note: previous" }`; `static int l = 5; /* { dg-message "12:note: previous" }`; `static int m; /* { dg-message "12:note: previous" }`; `int n; /* { dg-message "5:note: previous" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wredundant-decls" }`.
- In-source diagnostic annotations: 10 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
