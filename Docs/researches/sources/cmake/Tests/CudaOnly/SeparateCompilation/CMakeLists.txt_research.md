# Research: sources/cmake/Tests/CudaOnly/SeparateCompilation/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only separate compilation fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CUDASeparateLibA)`.
- Declares target `add_library(CUDASeparateLibB)`.
- Declares target `add_library(CUDASeparateLibC)`.
- Leans on the `add_library` command (3 use(s)).
- Leans on the `target_compile_features` command (3 use(s)).
- Leans on the `if` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `set_target_properties` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_library -> target_compile_features -> get_property -> if -> message` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `file1.h`, `file2.h`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
