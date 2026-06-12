# Research: sources/cmake/Tests/Complex/Library/test_preprocess.cmake

## Purpose
This helper CMake script belongs to the legacy Complex library regression fixture that checks exported C symbols and preprocessed-source generation and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `message` command (2 use(s)).
- Leans on the `set` command.
- Leans on the `file` command.
- Leans on the `if` command.
- Leans on the `else` command.
- Leans on the `endif` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> file -> if -> message -> else -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `testConly.h`.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
