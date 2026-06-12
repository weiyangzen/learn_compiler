# Research: sources/cmake/Tests/CudaOnly/EnableStandard/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only enable standard fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CUDAStatic11)`.
- Declares target `add_library(CUDADynamic11)`.
- Declares target `add_executable(CudaOnlyEnableStandard)`.
- Leans on the `add_library` command (2 use(s)).
- Leans on the `set_target_properties` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_library -> add_executable -> target_link_libraries -> target_compile_features -> set_target_properties -> foreach` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
