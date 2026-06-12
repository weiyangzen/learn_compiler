# Research: sources/cmake/Tests/Cuda/MixedStandardLevels3/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA mixed standard levels3 fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(MixedStandardLevels3)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.
- Leans on the `target_compile_features` command.
- Leans on the `if` command.
- Leans on the `set_property` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_executable -> target_compile_features -> if -> set_property -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `lib.cpp`.

## Integration points
- Coordinates with local fixture files such as `lib.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
