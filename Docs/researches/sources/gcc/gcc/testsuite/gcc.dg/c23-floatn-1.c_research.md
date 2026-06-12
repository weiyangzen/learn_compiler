# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-floatn-1.c

## Purpose
Research note for `c23-floatn-1` derived from its test directives and source patterns. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `IEC 60559 `_FloatN` and `_FloatNx` types`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Target availability gates are explicit: `float32`, `float32x`, `float64`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `dg-add-options:float32`, `dg-add-options:float64`, `dg-add-options:float32x`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics.

## Risks
Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Effective-target option bundles: `float32`, `float64`, `float32x`.
- Target gates: `float32`, `float32x`, `float64`.
