# Research: sources/cmake/Tests/CudaOnly/DeviceLTO/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only device l t o fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CUDA_dlto)`.
- Declares target `add_executable(CudaOnlyDeviceLTO)`.
- Leans on the `set_target_properties` command (3 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `list` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_library -> add_executable -> set -> if -> list -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Includes helper script or module `CheckIPOSupported`.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
