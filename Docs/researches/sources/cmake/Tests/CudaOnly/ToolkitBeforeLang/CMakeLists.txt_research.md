# Research: sources/cmake/Tests/CudaOnly/ToolkitBeforeLang/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only toolkit before lang fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyToolkitBeforeLang)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `if` command (3 use(s)).
- Leans on the `message` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> enable_language -> if -> message -> endif -> set` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
