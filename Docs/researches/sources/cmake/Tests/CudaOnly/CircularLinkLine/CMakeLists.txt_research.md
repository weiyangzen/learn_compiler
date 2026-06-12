# Research: sources/cmake/Tests/CudaOnly/CircularLinkLine/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only circular link line fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CUDACircularDeviceLinking1)`.
- Declares target `add_library(CUDACircularDeviceLinking2)`.
- Declares target `add_library(CUDACircularDeviceLinking3)`.
- Declares target `add_executable(CudaOnlyCircularLinkLine)`.
- Leans on the `target_link_libraries` command (4 use(s)).
- Leans on the `add_library` command (3 use(s)).
- Leans on the `set_target_properties` command (3 use(s)).
- Leans on the `set` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_library -> add_executable -> target_link_libraries -> set_target_properties` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
