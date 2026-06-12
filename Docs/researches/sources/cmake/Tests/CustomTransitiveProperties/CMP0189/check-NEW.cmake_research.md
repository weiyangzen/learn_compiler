# Research: sources/cmake/Tests/CustomTransitiveProperties/CMP0189/check-NEW.cmake

## Purpose
This helper CMake script belongs to the policy-specific custom-transitive-properties fixture that compares OLD and NEW CMP0189 link-interface expansion and provides a focused validation or configuration step that the neighboring build scripts call into.

## Important APIs/data structures
- Leans on the `set` command.
- Leans on the `include` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> include` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Includes helper script or module `${CMAKE_CURRENT_LIST_DIR}/../check-common.cmake`.

## Integration points
- Coordinates with local fixture files such as `CMakeLists.txt`, `check-OLD.cmake`.
- Lives under `sources/cmake/Tests/CustomTransitiveProperties/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
