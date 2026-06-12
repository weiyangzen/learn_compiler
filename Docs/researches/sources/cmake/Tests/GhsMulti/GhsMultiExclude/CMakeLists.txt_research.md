# Research: sources/cmake/Tests/GhsMulti/GhsMultiExclude/CMakeLists.txt

File profile: top-level or nested CMake project file; 19 lines / 475 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `exe1, lib1, lib2, lib3`; using commands including `cmake_minimum_required, project, if, add_link_options, endif, add_library`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, if, add_link_options, endif, add_library, set_target_properties, add_executable` Named targets/tests: `exe1, lib1, lib2, lib3`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiExclude/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
