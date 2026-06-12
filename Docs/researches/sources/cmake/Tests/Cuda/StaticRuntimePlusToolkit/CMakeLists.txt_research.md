# Research: sources/cmake/Tests/Cuda/StaticRuntimePlusToolkit/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA toolkit/runtime fixture for static cudart plus shared and static toolkit libraries and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(Common)`.
- Declares target `add_library(SharedToolkit)`.
- Declares target `add_library(StaticToolkit)`.
- Declares target `add_library(MixedToolkit)`.
- Declares target `add_executable(StaticRuntimePlusToolkit)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `target_link_libraries` command (8 use(s)).
- Leans on the `add_library` command (4 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> add_library -> target_link_libraries -> set_target_properties -> if -> target_compile_definitions` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `curand.cpp`.
- References sibling file `main.cpp`.
- References sibling file `mixed.cpp`.
- References sibling file `nppif.cpp`.
- References sibling file `shared.cpp`.
- References sibling file `static.cpp`.

## Integration points
- Coordinates with local fixture files such as `curand.cpp`, `main.cpp`, `mixed.cpp`, `nppif.cpp`, `shared.cpp`, `static.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
