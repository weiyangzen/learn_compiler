# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-15.c

## Purpose
PR middle-end/91458 - inconsistent warning for writing past the end of an array member Verify that the -Wstringop-overflow detection doesn't cause an ICE for either kind of VLAs (member and non-member). This GCC C testsuite file targets the `Wstringop-overflow-15.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wno-array-bounds" }`.

## Important APIs/Data Structures
- Functions: `void vla_unbounded (int n)`; `void vla_bounded (int n)`; `void member_vla_unbounded (int n)`; `void member_vla_bounded (int n)`.
- External declarations: `void sink (void*);`.

## Control Flow
Top-level control flow is carried by `vla_unbounded`, `vla_bounded`, `member_vla_unbounded`, `member_vla_bounded`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wno-array-bounds" }`.
- Target or expectation gating: `a[n] = n; // { dg-warning "\\\[-Wstringop-overflow" "pr82608" { xfail *-*-* } }`; `a[n] = n; // { dg-warning "\\\[-Wstringop-overflow" "pr82608" { xfail *-*-* } }`; `s.a[n] = n; // { dg-warning "\\\[-Wstringop-overflow" "pr82608" { xfail *-*-* } }`; `s.a[n] = n; // { dg-warning "\\\[-Wstringop-overflow" "pr82608" { xfail *-*-* } }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wno-array-bounds" }`.
- In-source diagnostic annotations: 8 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
