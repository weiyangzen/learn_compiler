# Research: sources/cmake/Tests/ComplexOneConfig/Executable/Included.cmake

## Purpose
This helper CMake script belongs to the one-config Complex executable fixture covering generated headers, compile flags, build events, and EXCLUDE_FROM_ALL behavior and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `get_directory_property` command.

## Control flow
- The script runs mostly top-to-bottom through `get_directory_property` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Coordinates with local fixture files such as `A.cxx`, `A.h`, `A.hh`, `A.txt`, `CMakeLists.txt`, `complex.cxx`.
- Lives under `sources/cmake/Tests/ComplexOneConfig/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
