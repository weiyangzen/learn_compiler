# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-imaginary-constants-4.c

## Purpose
Test that imaginary constants are diagnosed in C23 mode: -pedantic-errors. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `IEC 60559 `_FloatN` and `_FloatNx` types`, `complex arithmetic and type rules`.
- Important macros, constants, or builtins referenced directly in source: `JF32`, `JF64`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Target availability gates are explicit: `float32`, `float32x`, `float64`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `dg-add-options:float32`, `dg-add-options:float64`, `dg-add-options:float32x`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 12 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression. Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Effective-target option bundles: `float32`, `float64`, `float32x`.
- Target gates: `float32`, `float32x`, `float64`.
- Diagnostic contract: 12 error annotations.
