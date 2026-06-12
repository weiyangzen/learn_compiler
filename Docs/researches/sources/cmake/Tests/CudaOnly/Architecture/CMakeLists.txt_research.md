# Research: sources/cmake/Tests/CudaOnly/Architecture/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only architecture fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(Architecture)`.
- Declares target `add_executable(ArchitectureOff)`.
- Leans on the `set` command (4 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `add_executable` command (2 use(s)).
- Leans on the `set_property` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> if -> set -> else -> endif -> add_compile_definitions -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
