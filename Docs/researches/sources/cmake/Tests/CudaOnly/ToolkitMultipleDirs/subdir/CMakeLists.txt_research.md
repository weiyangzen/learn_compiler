# Research: sources/cmake/Tests/CudaOnly/ToolkitMultipleDirs/subdir/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only toolkit multiple dirs fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `find_package` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/ToolkitMultipleDirs/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
