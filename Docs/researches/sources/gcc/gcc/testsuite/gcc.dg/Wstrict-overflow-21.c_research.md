# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstrict-overflow-21.c

## Purpose
PR 32102: -Wall stomps on -Wstrict-overflow This GCC C testsuite file targets the `Wstrict-overflow-21.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 1 top-level function definition that create the warning trigger. Its behavior is gated by `{ dg-options "-fstrict-overflow -O2 -Wstrict-overflow=2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `int foo ()`.

## Control Flow
Top-level control flow is carried by `foo`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include for-loops.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-fstrict-overflow -O2 -Wstrict-overflow=2 -Wall" }`.
- Target or expectation gating: `for (i = 1, bits = 1; i > 0; i += i) /* { dg-warning "assuming signed overflow does not occur" "correct warning" { xfail *-*-* } }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- The file already documents an expected failure path, which means coverage differs across targets or compiler stages.
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-fstrict-overflow -O2 -Wstrict-overflow=2 -Wall" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
