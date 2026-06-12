# Research: sources/cmake/Tests/CudaOnly/ToolkitMultipleDirs/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only toolkit multiple dirs fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyToolkitMultipleDirs)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `message` command (9 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `find_package` command.
- Leans on the `add_subdirectory` command.
- Leans on the `if` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> add_subdirectory -> if -> message -> endif -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
