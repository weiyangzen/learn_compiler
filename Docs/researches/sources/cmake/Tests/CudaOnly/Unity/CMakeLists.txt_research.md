# Research: sources/cmake/Tests/CudaOnly/Unity/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only unity fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(UnityObjects)`.
- Declares target `add_executable(CudaOnlyUnity)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `set` command.
- Leans on the `add_library` command.
- Leans on the `add_executable` command.
- Leans on the `target_link_libraries` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_library -> add_executable -> target_link_libraries -> if -> set_property` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
