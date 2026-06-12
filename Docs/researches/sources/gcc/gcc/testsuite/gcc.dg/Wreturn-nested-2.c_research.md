# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-nested-2.c

## Purpose
This GCC C testsuite file targets the `Wreturn-nested-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 10 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wreturn-local-addr" }`.

## Important APIs/Data Structures
- Functions: `fun_t foo4(int n)`; `fun_t foo5(int n)`; `fun_t foo6(int n)`; `fun_t foo7(int n)`; `fun_t foo8(int n)`; `fun_t foo9(int n)`; `fun_t foo10(int n)`; `fun_t foo11()` ...
- Typedefs: `typedef int (*fun_t)();`.

## Control Flow
Top-level control flow is carried by `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, `foo12`, `foo13`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include nested functions.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wreturn-local-addr" }`.
- Target or expectation gating: `{ dg-require-effective-target trampolines }`.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Target-specific lowering or alignment rules can change which diagnostic fires first, especially in object-size and overflow tests.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wreturn-local-addr" }`.
- Effective-target guards: `{ dg-require-effective-target trampolines }`.
- In-source diagnostic annotations: 10 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
