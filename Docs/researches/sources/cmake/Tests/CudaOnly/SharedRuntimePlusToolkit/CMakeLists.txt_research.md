# Research: sources/cmake/Tests/CudaOnly/SharedRuntimePlusToolkit/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only shared runtime plus toolkit fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(Common)`.
- Declares target `add_library(SharedToolkit)`.
- Declares target `add_library(StaticToolkit)`.
- Declares target `add_library(MixedToolkit)`.
- Declares target `add_executable(CudaOnlySharedRuntimePlusToolkit)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `target_link_libraries` command (6 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> add_library -> target_link_libraries -> set_target_properties -> if -> target_compile_definitions` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
