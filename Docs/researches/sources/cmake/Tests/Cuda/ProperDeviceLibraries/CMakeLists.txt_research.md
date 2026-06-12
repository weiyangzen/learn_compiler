# Research: sources/cmake/Tests/Cuda/ProperDeviceLibraries/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA device-linking fixture for threads and explicit device-library flags and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(ProperDeviceLibraries)`.
- Declares target `add_library(UseThreadsMixed)`.
- Declares target `add_library(UseThreadsCuda)`.
- Declares target `add_library(UseExplicitPThreadsFlag)`.
- Declares target `add_library(UseExplicitLThreadsFlag)`.
- Declares target `add_library(UseExplicitLongThreadsFlag)`.
- Uses `find_package(Threads)` or equivalent toolkit discovery.
- Leans on the `target_link_libraries` command (8 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> find_package -> if -> endif -> add_executable -> set_target_properties` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `Threads` being discoverable.
- References sibling file `use_pthreads.cxx`.

## Integration points
- Coordinates with local fixture files such as `use_pthreads.cxx`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
