# Research: sources/cmake/Tests/CudaOnly/CUBIN/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only c u b i n fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyCUBIN)`.
- Declares target `add_library(CudaCUBIN)`.
- Declares target `add_executable(CudaOnlyCUBIN)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set_property` command (3 use(s)).
- Leans on the `set` command (2 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `add_executable` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> unset -> project -> set -> list -> if -> add_executable -> return` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
