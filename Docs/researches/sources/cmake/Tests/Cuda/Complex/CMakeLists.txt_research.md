# Research: sources/cmake/Tests/Cuda/Complex/CMakeLists.txt

## Purpose
This top-level build script belongs to the mixed C++/CUDA linking fixture that chains shared, static, and separable-compilation targets together and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CudaComplexCppBase)`.
- Declares target `add_library(CudaComplexSharedLib)`.
- Declares target `add_library(CudaComplexSeperableLib)`.
- Declares target `add_library(CudaComplexMixedLib)`.
- Declares target `add_executable(CudaComplex)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set` command (4 use(s)).
- Leans on the `add_library` command (4 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_library -> target_link_libraries -> add_executable -> set_target_properties -> if` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `dynamic.cpp`.
- References sibling file `main.cpp`.
- References sibling file `mixed.cpp`.

## Integration points
- Coordinates with local fixture files such as `dynamic.cpp`, `file1.h`, `file2.h`, `main.cpp`, `mixed.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
