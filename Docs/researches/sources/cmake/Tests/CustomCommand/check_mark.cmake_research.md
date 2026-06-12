# Research: sources/cmake/Tests/CustomCommand/check_mark.cmake

## Purpose
This helper CMake script belongs to the broad custom-command regression fixture for generated sources, wrapper tools, command quoting, and build-event ordering and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `if` command.
- Leans on the `message` command.
- Leans on the `else` command.
- Leans on the `file` command.
- Leans on the `endif` command.

## Control flow
- The script runs mostly top-to-bottom through `if -> message -> else -> file -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `compare_options.cmake`, `empty_command.cxx`, `gen_redirect_in.c`, `generator.cxx`, `mac_fw.c`.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
