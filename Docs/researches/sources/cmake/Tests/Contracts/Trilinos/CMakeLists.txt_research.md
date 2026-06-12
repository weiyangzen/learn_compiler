# Research: sources/cmake/Tests/Contracts/Trilinos/CMakeLists.txt

## Purpose
This top-level build script belongs to the Trilinos contract fixture that downloads, patches, and validates a dashboard-style external build and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `set` command (9 use(s)).
- Leans on the `message` command (5 use(s)).
- Leans on the `if` command (5 use(s)).
- Leans on the `endif` command (5 use(s)).
- Leans on the `include` command (4 use(s)).
- Leans on the `externalproject_add` command (3 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> include -> message -> if -> set -> endif -> string` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `ExternalProject`.
- Includes helper script or module `${CMAKE_CURRENT_SOURCE_DIR}/LocalOverrides.cmake`.
- Includes helper script or module `${CMAKE_CURRENT_BINARY_DIR}/LocalOverrides.cmake`.
- Includes helper script or module `${CMAKE_CURRENT_SOURCE_DIR}/../Home.cmake`.
- References sibling file `Patch.cmake`.

## Integration points
- Coordinates with local fixture files such as `Configure.cmake`, `Patch.cmake`.

## Risks
- Network/download behavior and external source layout are part of the contract, making the fixture sensitive to upstream availability and cache state.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
