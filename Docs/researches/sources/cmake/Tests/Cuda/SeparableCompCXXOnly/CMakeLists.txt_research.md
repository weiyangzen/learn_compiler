# Research: sources/cmake/Tests/Cuda/SeparableCompCXXOnly/CMakeLists.txt

## Purpose
This top-level build script belongs to the separable-compilation fixture that enables CUDA device-link setup even when the target source is only C++ and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(SeparableCompCXXOnly)`.
- Leans on the `set` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> project -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `main.cpp`.

## Integration points
- Coordinates with local fixture files such as `main.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
