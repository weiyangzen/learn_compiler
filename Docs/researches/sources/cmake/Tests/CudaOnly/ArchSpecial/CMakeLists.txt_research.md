# Research: sources/cmake/Tests/CudaOnly/ArchSpecial/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only arch special fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyArchSpecial)`.
- Leans on the `set` command (10 use(s)).
- Leans on the `if` command (5 use(s)).
- Leans on the `endif` command (5 use(s)).
- Leans on the `string` command (4 use(s)).
- Leans on the `list` command (4 use(s)).
- Leans on the `try_compile` command (3 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> if -> set -> endif -> function -> string -> list` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
