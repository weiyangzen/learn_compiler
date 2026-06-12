# Research: sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/CMakeLists.txt

File profile: top-level or nested CMake project file; 12 lines / 369 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, using commands including `cmake_minimum_required, project, add_subdirectory, add_dependencies`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_subdirectory, add_dependencies` Referenced includes/sub-build inputs: `exec; lib; protolib`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `exec; lib; protolib`.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
