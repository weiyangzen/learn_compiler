# Research: sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/exec/CMakeLists.txt

File profile: top-level or nested CMake project file; 11 lines / 411 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `exe1`; using commands including `cmake_minimum_required, add_executable, target_link_libraries, target_include_directories, if, target_link_options`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, add_executable, target_link_libraries, target_include_directories, if, target_link_options, endif` Named targets/tests: `exe1` Referenced includes/sub-build inputs: `exe1 lib1`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `exe1 lib1`.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/exec/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
