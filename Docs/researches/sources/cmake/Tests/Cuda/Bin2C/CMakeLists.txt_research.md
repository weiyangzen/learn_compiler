# Research: sources/cmake/Tests/Cuda/Bin2C/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA toolkit fixture that verifies bin2c can convert generated binary payloads into headers and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(generate)`.
- Declares target `add_executable(CudaBin2C)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `add_executable` command (2 use(s)).
- Leans on the `add_custom_command` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> add_executable -> add_custom_command -> target_include_directories` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `generate.cpp`.
- References sibling file `verify.cpp`.

## Integration points
- Coordinates with local fixture files such as `generate.cpp`, `verify.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
