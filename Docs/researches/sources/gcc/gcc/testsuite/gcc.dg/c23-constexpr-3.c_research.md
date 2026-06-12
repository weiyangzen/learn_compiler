# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-constexpr-3.c

## Purpose
Test C23 constexpr.  Invalid code. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `thread-local storage declarations`, `atomic-qualified types and `<stdatomic.h>` contracts`, `null pointer literal support`, `C23 `constexpr` objects and compound literals`, `GNU `typeof` interactions with standard C modes`, `UTF-8 string literal typing`.
- Key functions or symbols touched by the file: `v34`, `v35`, `v37`, `v38`, `v40`, `v41`, `exp`, `__builtin_complex`, `f0`, `_Atomic`.
- Named data structures: `struct v7`, `union v8`, `struct v9`, `union v10`, `struct v16`, `union v18`, `struct v20`, `union v23`, `enum v26`, `struct v28`, `union v30`, `struct t45`.
- Important macros, constants, or builtins referenced directly in source: `E81`, `E82`, `E87`, `E88`, `__LONG_LONG_MAX__`, `VLA`, `FS14`, `FS15`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`. Execution or semantic checks rely on external entry points and builtins including `__builtin_complex`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 170 expected error annotations, 4 expected warning annotations, 1 context message annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 170 error annotations, 4 warning annotations, 1 message annotations.
