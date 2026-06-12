# Research: sources/cmake/Tests/GhsMulti/GhsMultiDuplicateSourceFilenames/CMakeLists.txt

File profile: top-level or nested CMake project file; 17 lines / 344 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `demo, libdemo`; using commands including `cmake_minimum_required, project, add_library, add_executable, target_link_libraries, if`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, add_executable, target_link_libraries, if, target_link_options, endif` Named targets/tests: `demo, libdemo` Referenced includes/sub-build inputs: `demo libdemo`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `demo libdemo`.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiDuplicateSourceFilenames/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
