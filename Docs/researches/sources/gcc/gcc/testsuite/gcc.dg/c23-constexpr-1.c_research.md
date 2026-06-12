# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-constexpr-1.c

## Purpose
Test C23 constexpr.  Valid code, compilation tests. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C23 `static_assert` keyword spelling`, `atomic-qualified types and `<stdatomic.h>` contracts`, ``<float.h>` floating-point limit and format macros`, `null pointer literal support`, `C23 `constexpr` objects and compound literals`, `GNU `typeof` interactions with standard C modes`, `UTF-8 string literal typing`, `alignment specifiers and queries`.
- Included headers or local fixtures: `<float.h>`.
- Key functions or symbols touched by the file: `__builtin_complex`, `f0`, `endif`.
- Named data structures: `struct s15`, `struct s18`, `union u20`, `struct s57`, `union u58`, `struct s67`, `struct s68`, `union u69`, `struct s70`, `enum e80`, `struct s93`, `struct s105`.
- Important macros, constants, or builtins referenced directly in source: `FLT_MIN_EXP`, `FLT_MANT_DIG`, `DBL_MIN_EXP`, `DBL_MANT_DIG`, `E80`, `FE80`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths. In this file, preprocessor conditionals gate the pass/fail result; loop constructs are part of the exercised syntax; switch dispatch is present in the exercised path.

## Dependencies
Headers or local include files: `<float.h>`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `__builtin_complex`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 8 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Includes: `<float.h>`.
- Diagnostic contract: 8 warning annotations.
