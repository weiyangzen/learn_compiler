# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-1.c

## Purpose
Copyright (C) 2001 Free Software Foundation, Inc. This GCC C testsuite file targets the `Wshadow-1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-error`, `dg-message`, `dg-bogus`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wshadow -pedantic-errors" }`.

## Important APIs/Data Structures
- Functions: `void foo (double decl1)`; `void foo1 (int d)`; `void foo2 (int d)`; `void foo3 ()`.
- Key globals or file-scope declarations: `int decl1;`.

## Control Flow
Top-level control flow is carried by `foo`, `foo1`, `foo2`, `foo3`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wshadow -pedantic-errors" }`.
- Target or expectation gating: `{ dg-error "redeclared as different" "" { target *-*-* } .-1 }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `int decl1; /* { dg-message "shadowed declaration" }`; `void foo1 (int d) /* { dg-message "note: previous definition" }`; `double d; /* { dg-bogus "warning" "warning in place of error" }`; `void foo2 (int d) /* { dg-message "shadowed declaration" }`; `int local; /* { dg-message "shadowed declaration" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wshadow -pedantic-errors" }`.
- In-source diagnostic annotations: 9 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
