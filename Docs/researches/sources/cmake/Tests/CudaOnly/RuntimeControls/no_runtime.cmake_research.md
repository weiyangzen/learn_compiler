# Research: sources/cmake/Tests/CudaOnly/RuntimeControls/no_runtime.cmake

## Purpose
This helper CMake script belongs to the CUDA-only runtime controls fixture and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `if` command (2 use(s)).
- Leans on the `message` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `execute_process` command.

## Control flow
- The script runs mostly top-to-bottom through `execute_process -> if -> message -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `uses_static_runtime.cmake`, `verify_runtime.cmake`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
