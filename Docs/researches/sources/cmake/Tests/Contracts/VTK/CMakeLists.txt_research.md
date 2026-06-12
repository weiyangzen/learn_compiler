# Research: sources/cmake/Tests/Contracts/VTK/CMakeLists.txt

## Purpose
This top-level build script belongs to the VTK contract fixture that launches a dashboard build through ExternalProject and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `include` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `set` command.
- Leans on the `if` command.
- Leans on the `site_name` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> include -> set -> if -> site_name -> endif -> configure_file` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `ExternalProject`.
- Includes helper script or module `${CMAKE_CURRENT_SOURCE_DIR}/../Home.cmake`.

## Integration points
- Coordinates with local fixture files such as `Configure.cmake`.

## Risks
- Network/download behavior and external source layout are part of the contract, making the fixture sensitive to upstream availability and cache state.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
