# Research: sources/cmake/Tests/CudaOnly/PDB/check_pdbs.cmake

## Purpose
This helper CMake script belongs to the CUDA-only p d b fixture and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `if` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `message` command (2 use(s)).
- Leans on the `return` command.
- Leans on the `foreach` command.
- Leans on the `else` command.

## Control flow
- The script runs mostly top-to-bottom through `if -> return -> endif -> foreach -> message -> else -> endforeach` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
