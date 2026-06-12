# Research: sources/gcc/gcc/testsuite/c-c++-common/has-feature-pedantic.c

## Purpose
This preprocessor feature-detection test validates `__has_feature`/`__has_extension` answers in `has-feature-pedantic.c`, using `#if` gates and `#error` sentinels so any mismatch fails compilation immediately.

## Important APIs/Data Structures
- Global state/declarations that carry the test condition: `int foo`.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Compilation flags pinned by the test: `-pedantic-errors`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-pedantic-errors`.
