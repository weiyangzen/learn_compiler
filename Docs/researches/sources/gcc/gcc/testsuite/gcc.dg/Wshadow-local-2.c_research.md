# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-local-2.c

## Purpose
This GCC C testsuite file targets the `Wshadow-local-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, `dg-bogus`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wshadow=local" }`.

## Important APIs/Data Structures
- Functions: `int func1(int x)`; `int func2(int i)`; `int func3()`; `void func4()`.
- Data structures: `struct Bar { };`.
- Key globals or file-scope declarations: `struct Bar bar;`; `int val;`.

## Control Flow
Top-level control flow is carried by `func1`, `func2`, `func3`, `func4`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals, for-loops, nested functions.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wshadow=local" }`.
- Target or expectation gating: `{ dg-bogus "shadows a global" "" { target *-*-* } .-1 }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `struct Bar bar; /* { dg-bogus "shadowed declaration" }`; `int val; /* { dg-bogus "shadowed declaration" }`; `int func1(int x) { /* { dg-bogus "shadowed declaration" }`; `int val; /* { dg-bogus "shadows a global" }`; `int a = 3; /* { dg-message "shadowed declaration" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wshadow=local" }`.
- In-source diagnostic annotations: 13 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
