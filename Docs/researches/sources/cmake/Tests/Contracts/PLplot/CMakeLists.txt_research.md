# Research: sources/cmake/Tests/Contracts/PLplot/CMakeLists.txt

## Purpose
This top-level build script belongs to the PLplot contract fixture that drives an ExternalProject clone and configure/build invocation and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `include` command (2 use(s)).
- Leans on the `set` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `file` command.
- Leans on the `separate_arguments` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> include -> set -> file -> separate_arguments -> if -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `ExternalProject`.
- Includes helper script or module `${CMAKE_CURRENT_SOURCE_DIR}/../Home.cmake`.

## Integration points
- Coordinates with local fixture files such as `Configure.cmake`.

## Risks
- Network/download behavior and external source layout are part of the contract, making the fixture sensitive to upstream availability and cache state.
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
