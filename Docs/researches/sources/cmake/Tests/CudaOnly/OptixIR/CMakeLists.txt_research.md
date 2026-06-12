# Research: sources/cmake/Tests/CudaOnly/OptixIR/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only optix i r fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CudaOptix)`.
- Declares target `add_executable(CudaOnlyOptixIR)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set_property` command (4 use(s)).
- Leans on the `if` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `target_compile_definitions` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_library -> if -> set_property -> endif -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
