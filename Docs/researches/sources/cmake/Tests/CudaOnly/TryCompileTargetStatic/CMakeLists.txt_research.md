# Research: sources/cmake/Tests/CudaOnly/TryCompileTargetStatic/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only try compile target static fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyTryCompileTargetStatic)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `set` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> set -> project -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
