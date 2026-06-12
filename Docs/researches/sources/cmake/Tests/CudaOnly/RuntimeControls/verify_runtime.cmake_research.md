# Research: sources/cmake/Tests/CudaOnly/RuntimeControls/verify_runtime.cmake

## Purpose
This helper CMake script belongs to the CUDA-only runtime controls fixture and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `list` command (2 use(s)).
- Leans on the `string` command.
- Leans on the `file` command.
- Leans on the `if` command.
- Leans on the `message` command.
- Leans on the `endif` command.

## Control flow
- The script runs mostly top-to-bottom through `string -> file -> list -> if -> message -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `no_runtime.cmake`, `uses_static_runtime.cmake`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
