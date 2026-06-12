# Research: sources/cmake/Tests/CustomCommandByproducts/External/CMakeLists.txt

## Purpose
This top-level build script belongs to the external-project byproduct fixture that builds an imported static library producer and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(ExternalLibrary)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_library` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_library` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `ExternalLibrary.c`.

## Integration points
- Coordinates with local fixture files such as `ExternalLibrary.c`.
- Lives under `sources/cmake/Tests/CustomCommandByproducts/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
