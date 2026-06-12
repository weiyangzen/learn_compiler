# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-complit-3.c

## Purpose
Test C23 storage class specifiers in compound literals.  Thread-local. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Included headers or local fixtures: `<stddef.h>`.
- Key functions or symbols touched by the file: `f`, `g`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature.

## Dependencies
Headers or local include files: `<stddef.h>`. Target availability gates are explicit: `tls`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics.

## Risks
Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Target gates: `tls`.
- Includes: `<stddef.h>`.
