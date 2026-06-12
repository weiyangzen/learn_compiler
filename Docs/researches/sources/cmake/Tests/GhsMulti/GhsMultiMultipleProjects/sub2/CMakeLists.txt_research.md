# Research: sources/cmake/Tests/GhsMulti/GhsMultiMultipleProjects/sub2/CMakeLists.txt

File profile: top-level or nested CMake project file; 10 lines / 300 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `exe3, lib3`; using commands including `cmake_minimum_required, project, add_library, add_executable, target_link_libraries`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, add_executable, target_link_libraries` Named targets/tests: `exe3, lib3` Referenced includes/sub-build inputs: `exe3 lib1 lib3`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `exe3 lib1 lib3`.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiMultipleProjects/sub2/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
