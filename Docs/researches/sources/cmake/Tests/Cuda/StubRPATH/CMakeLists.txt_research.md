# Research: sources/cmake/Tests/Cuda/StubRPATH/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA driver-stub fixture that checks imported stub libraries do not inject runtime search paths and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(imported_stub)`.
- Declares target `add_executable(StubRPATH)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set_target_properties` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `find_package` command.
- Leans on the `find_library` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> find_library -> add_library -> set_target_properties -> set -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `main.cxx`.

## Integration points
- Coordinates with local fixture files such as `main.cxx`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
