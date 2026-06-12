# Research: sources/cmake/Tests/Cuda/ObjectLibrary/Conflicts/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA object-library conflict fixture for duplicate output-name handling and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CudaConflicts)`.
- Leans on the `add_library` command.

## Control flow
- The script runs mostly top-to-bottom through `add_library` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
