# Research: sources/cmake/Tests/CudaOnly/SharedRuntimeViaCUDAFlags/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only shared runtime via c u d a flags fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlySharedRuntimeViaCUDAFlags)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `cmake_minimum_required` command.
- Leans on the `set` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.
- Leans on the `if` command.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> set -> project -> add_executable -> if -> find_package -> set_property -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
