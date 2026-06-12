# Research: sources/cmake/Tests/Cuda/Sanitizer/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA sanitizer fixture that exercises the imported sanitizer toolkit target and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaSanitizer)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `if` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `enable_testing` command.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> enable_testing -> find_package -> if -> add_executable -> target_link_libraries -> add_test` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `test_sanitizer.cpp`.

## Integration points
- Coordinates with local fixture files such as `test_sanitizer.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
