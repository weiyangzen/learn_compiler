# Research: sources/gcc/gcc/testsuite/gcc.dg/Wshadow-3.c

## Purpose
Test warnings for shadowing in function prototype scope: generally useless but of use if the parameter is used within the scope.  Bug 529. This GCC C testsuite file targets the `Wshadow-3.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-message`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-std=gnu89 -Wshadow" }`.

## Important APIs/Data Structures
- Functions: `int f4(int v)`; `int f5(int v, int x[v])`; `int f6(int x)`; `int f10(v)`.
- External declarations: `int f1(int v);`; `int f2(int v, int x[v]);`; `int f3(int v, int y[sizeof(v)]);`; `int f7(v) int v;`; `int f8(v, w) int v;`; `int f9(x) int x;`; `int f11(int a, int b(int a));`; `int f12(int a, int b(int a, int x[a]));`.
- Key globals or file-scope declarations: `int v;`; `int w[v];`.

## Control Flow
Top-level control flow is carried by `f4`, `f5`, `f6`, `f10`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-std=gnu89 -Wshadow" }`.
- Target or expectation gating: `{ dg-message "shadowed declaration" "outer parm" { target *-*-* } .-1 }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `int v; /* { dg-message "shadowed declaration" }`; `{ dg-message "shadowed declaration" "outer parm" { target *-*-* } .-1 }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-std=gnu89 -Wshadow" }`.
- In-source diagnostic annotations: 10 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
