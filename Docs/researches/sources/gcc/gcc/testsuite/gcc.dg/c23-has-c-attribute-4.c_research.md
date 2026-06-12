# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-has-c-attribute-4.c

## Purpose
Test __has_c_attribute.  Test syntax errors. This is a preprocessing-only `c23` test, so the source is validating macro exposure, conditional expressions, or keyword availability before code generation starts.

## Important APIs/Data Structures
- Language or library features under test: ``__has_c_attribute` preprocessing operator`.

## Control Flow
The file is consumed as a preprocessing test: directive expansion and conditional compilation determine success, and no object code or runtime path is required. In this file, preprocessor conditionals gate the pass/fail result.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do preprocess` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 5 expected error annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression. Preprocessing-only coverage proves macro presence and conditional behavior but usually does not validate final runtime values or code generation.

## Test/Build Signals
- Primary mode: `preprocess`.
- Declared options: `-std=c23 -pedantic-errors`.
- Diagnostic contract: 5 error annotations.
