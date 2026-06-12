# Research: sources/cmake/Tests/CudaOnly/WithDefs/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only with defs fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyWithDefs)`.
- Leans on the `set` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_definitions` command.
- Leans on the `add_executable` command.
- Leans on the `set_source_files_properties` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> add_definitions -> add_executable -> set_source_files_properties -> target_compile_options -> target_compile_definitions` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
