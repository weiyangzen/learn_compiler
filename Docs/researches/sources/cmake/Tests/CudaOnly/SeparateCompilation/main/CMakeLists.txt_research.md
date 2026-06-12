# Research: sources/cmake/Tests/CudaOnly/SeparateCompilation/main/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only separate compilation fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlySeparateCompilation)`.
- Leans on the `if` command (2 use(s)).
- Leans on the `set_property` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `add_executable` command.
- Leans on the `target_link_libraries` command.
- Leans on the `set_target_properties` command.

## Control flow
- The script runs mostly top-to-bottom through `add_executable -> target_link_libraries -> set_target_properties -> if -> set_property -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/SeparateCompilation/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
