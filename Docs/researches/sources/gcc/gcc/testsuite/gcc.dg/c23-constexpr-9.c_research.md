# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-constexpr-9.c

## Purpose
Test C23 constexpr.  Invalid code, compilation tests, IEEE arithmetic. A conversion from signaling NaN to quiet NaN in a different format or type. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 `constexpr` objects and compound literals`, `complex arithmetic and type rules`.
- Key functions or symbols touched by the file: `__builtin_nans`, `__builtin_nansf`, `__builtin_complex`, `f0`.
- Important macros, constants, or builtins referenced directly in source: `__DBL_MIN__`, `__DBL_MAX__`, `__LONG_LONG_MAX__`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Target availability gates are explicit: `inff`, `large_double`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `dg-add-options:ieee`. Execution or semantic checks rely on external entry points and builtins including `__builtin_nans`, `__builtin_nansf`, `__builtin_complex`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 27 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression. Feature availability is target-sensitive, especially for `_FloatN` families and floating environment support, so backend capability drift can change reachability.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Effective-target option bundles: `ieee`.
- Target gates: `inff`, `large_double`.
- Diagnostic contract: 27 error annotations.
