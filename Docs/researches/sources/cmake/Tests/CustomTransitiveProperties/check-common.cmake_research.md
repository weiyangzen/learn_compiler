# Research: sources/cmake/Tests/CustomTransitiveProperties/check-common.cmake

## Purpose
This helper CMake script belongs to the custom-transitive-properties fixture that inspects transitive custom properties and link interface expansion and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `string` command (6 use(s)).
- Leans on the `file` command.
- Leans on the `if` command.
- Leans on the `message` command.
- Leans on the `endif` command.

## Control flow
- The script runs mostly top-to-bottom through `string -> file -> if -> message -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `check-args.c`, `check.cmake`, `main.c`, `main10.c`, `main20.c`.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
- Generated files are part of the observed output surface and often compared by follow-up verification scripts.
