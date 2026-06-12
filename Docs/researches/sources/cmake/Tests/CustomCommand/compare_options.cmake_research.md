# Research: sources/cmake/Tests/CustomCommand/compare_options.cmake

## Purpose
This helper CMake script belongs to the broad custom-command regression fixture for generated sources, wrapper tools, command quoting, and build-event ordering and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `set` command (5 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `list` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `foreach` command.
- Leans on the `endforeach` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> foreach -> if -> list -> endif -> endforeach -> message` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `check_mark.cmake`, `empty_command.cxx`, `gen_redirect_in.c`, `generator.cxx`, `mac_fw.c`.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
