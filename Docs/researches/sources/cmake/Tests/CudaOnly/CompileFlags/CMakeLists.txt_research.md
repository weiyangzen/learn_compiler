# Research: sources/cmake/Tests/CudaOnly/CompileFlags/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only compile flags fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyCompileFlags)`.
- Leans on the `if` command (2 use(s)).
- Leans on the `set` command (2 use(s)).
- Leans on the `else` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `target_compile_options` command (2 use(s)).
- Leans on the `set_property` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> if -> set -> else -> endif -> add_executable -> target_compile_definitions` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
