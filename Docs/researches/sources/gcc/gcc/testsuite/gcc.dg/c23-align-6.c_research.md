# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-align-6.c

## Purpose
Test C23 alignof returning minimum alignment for a type. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Language or library features under test: `alignment specifiers and queries`.
- Included headers or local fixtures: `"c11-align-6.c"`.

## Control Flow
The file is run after compilation, so runtime behavior is part of the oracle even if helper functions carry most of the logic.

## Dependencies
Headers or local include files: `"c11-align-6.c"`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics. Local source inclusion means the test reuses sibling test fragments directly, which couples it to those files as shared fixtures.

## Risks
Cross-file fixtures introduce coupling: editing the helper file can silently alter multiple tests at once.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -pedantic-errors`.
- Includes: `"c11-align-6.c"`.
