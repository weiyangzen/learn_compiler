# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-enum-7.c

## Purpose
Test C23 enumerations with fixed underlying type.  Invalid code. An enum type specifier may only be used when the enum is defined, or in a. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Language or library features under test: `C11 `_Noreturn` function specifier`, `thread-local storage declarations`, `GNU `typeof` interactions with standard C modes`, `alignment specifiers and queries`, `C23 built-in boolean type behavior`.
- Key functions or symbols touched by the file: `f14`, `f16`, `f17`, `f20`.
- Named data structures: `enum e1`, `enum e2`, `enum e3`, `enum e4`, `enum e5`, `enum e6`, `enum e7`, `enum e8`, `enum e9`, `enum e10`, `enum e11`, `enum e12`.
- Important macros, constants, or builtins referenced directly in source: `E10`, `E11`, `E12`, `E19`, `E20`, `E21`, `E22`, `E23`, `E24`, `E26`, `E28`, `E30`.

## Control Flow
Compilation itself is the oracle: annotated declarations and expressions are expected to trigger specific diagnostics while still exercising parser and semantic analysis paths.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 38 expected error annotations, 4 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 38 error annotations, 4 warning annotations.
