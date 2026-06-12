# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-25.c

## Purpose
PR tree-optimization/105604  - ICE: in tree_to_shwi with vla in struct and sprintf This GCC C testsuite file targets the `Wrestrict-25.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void sprintf_S_a8_an_bn (int n, int i, int j)`.
- External declarations: `extern int sprintf (char*, const char*, ...);`; `void* sink (void*);`.

## Control Flow
Top-level control flow is carried by `sprintf_S_a8_an_bn`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- Target or expectation gating: `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }` ...
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" "pr??????" { xfail *-*-* } }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- In-source diagnostic annotations: 12 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
